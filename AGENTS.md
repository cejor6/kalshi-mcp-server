# Agent guide

This file is for **any agent** working on this repo — Claude Code, Cursor,
Codex, Aider, etc. Conventions live here; tool-specific files (like
`CLAUDE.md`) simply point back to this document.

If you're a human reading this for the first time, it's also a perfectly
good architectural overview — start with the "Repo layout" and "How
authentication works" sections.

---

## What this project is

A Model Context Protocol server for [Kalshi](https://kalshi.com),
implemented in Python on top of [FastMCP](https://github.com/jlowin/fastmcp).
It speaks the Kalshi REST API (and eventually the WebSocket API) and
exposes tools + resources that an LLM agent can use to query markets,
inspect a portfolio, and place trades.

The repo is designed to be **forked**. Conventions, safety controls, and
documentation should be useful to anyone who clones the project. Write
for a stranger, not for the current owner.

---

## Repo layout

```
kalshi-mcp-server/
├── src/kalshi_mcp_server/
│   ├── auth.py          RSA-PSS request signer
│   ├── rate_limit.py    Token-bucket limiter (Kalshi's read/write model)
│   ├── config.py        Env loader + prod/trading safety guards
│   ├── safety.py        Order-time controls (size, daily cap, reserve)
│   ├── errors.py        Exception hierarchy
│   ├── cli.py           FastMCP entrypoint + HTTP startup policy
│   ├── oauth.py         GitHub OAuth proxy + identity allowlist middleware
│   ├── http_guard.py    No-auth HTTP: loopback-bind check, Host/Origin guard
│   ├── tools/           MCP tool implementations
│   └── resources/       MCP resource implementations
├── tests/               pytest suite
├── .github/workflows/   CI (tests on PRs), Release (image build on tag)
├── Dockerfile           Multi-stage build, non-root runtime
├── pyproject.toml       Package metadata + ruff + pytest config
├── server.json / .yaml  MCP server registry manifests
├── AGENTS.md            This file
├── CLAUDE.md            Stub pointing here (Claude Code-specific)
├── CLAUDE.local.md      [GITIGNORED] Personal notes for a single dev
└── DEPLOY.md            Self-deployment guide (Pattern A: image-deploy)
```

---

## How authentication works

Kalshi uses RSA-PSS request signing. The contract is brittle — get any
piece wrong and the API returns `signature_invalid`. See `src/kalshi_mcp_server/auth.py`
for the canonical implementation.

Three things to remember:

1. **Path is signed without the query string.** `?limit=50` is part of
   the request but NOT part of the signed message. The `_path_without_query`
   helper handles this.
2. **Timestamp is in MILLISECONDS.** Not seconds. `time.time() * 1000`.
3. **The body is not signed.** Only `timestamp + METHOD + path`.

Headers on every authenticated request:
- `KALSHI-ACCESS-KEY` — the key ID
- `KALSHI-ACCESS-TIMESTAMP` — ms since epoch
- `KALSHI-ACCESS-SIGNATURE` — base64 of the RSA-PSS signature

WebSocket auth uses the same scheme. Sign `GET /trade-api/ws/v2` and pass
the headers on the upgrade handshake.

**Demo and prod use SEPARATE key pairs.** Cross-using a key produces an
auth failure that's hard to debug.

References:
- https://docs.kalshi.com/getting_started/api_keys
- https://docs.kalshi.com/getting_started/making_your_first_request

---

## How rate limiting works

As of April 2026, Kalshi uses a token-bucket model with **separate read
and write budgets** per account. See `src/kalshi_mcp_server/rate_limit.py`.

Tier defaults (read/write tokens per second):

| Tier      | Read | Write |
|-----------|------|-------|
| Basic     | 200  | 100   |
| Advanced  | 300  | 300   |
| Premier   | 1000 | 1000  |
| Paragon   | 2000 | 2000  |
| Prime     | 4000 | 4000  |

Most endpoints cost 10 tokens. Batch operations bill per item (except
`BatchCancelOrders`, which charges 0.2 per cancel). HTTP 429 is returned
with **no `Retry-After` header** — clients must back off themselves.

The limiter is consulted client-side BEFORE a request goes out, so the
server doesn't spam Kalshi during overload.

Reference: https://docs.kalshi.com/getting_started/rate_limits

---

## Safety model

Two startup guards (`src/kalshi_mcp_server/config.py`):

1. **`KALSHI_ENV=prod` requires `KALSHI_ALLOW_PROD=1`.** Refuses to start
   otherwise. This is intentional — a typo in a shell env shouldn't be
   enough to route real money.
2. **`KALSHI_TRADING_ENABLED=0` is the default.** Order placement
   (`kalshi_prepare_order` / `kalshi_confirm_order`) refuses to execute. Set
   the flag to `1` to enable it. **Cancel and decrease
   (`kalshi_cancel_order`, `kalshi_decrease_order`) deliberately stay
   available with the flag off** — they only ever reduce exposure, and
   blocking them would prevent an emergency cancel on a server an operator
   just flipped to read-only. `tests/test_order_safety.py` pins this.

Four per-order checks (`src/kalshi_mcp_server/safety.py`), all enforced
locally before any request goes to Kalshi:

- `MCP_MAX_ORDER_SIZE_USD` — refuse orders whose worst-case cost exceeds it.
- `MCP_DAILY_LIMIT_USD` — refuse if projected daily spend would exceed it.
- `MCP_MAX_CONTRACTS_PER_ORDER` — refuse orders with more contracts than this.
- `MCP_CASH_RESERVE_USD` — refuse if the order would leave less than this
  in cash. Checked at confirm — on the first send AND on every retry —
  against a fresh `GET /portfolio/balance` (`balance`, available cash in
  cents) minus the reserved cost of every OTHER pending order whose send
  outcome is unknown (it may land later without showing in the balance yet;
  if it already landed it is counted twice, the safe direction). If the read
  fails while a non-zero reserve is active, the order is refused (fail
  closed). With a `0` reserve the balance isn't read.

**Worst-case cost has ONE formula:** `OrderIntent.worst_case_cost_cents()` —
notional at the limit price (a sell counts as the complementary buy,
`100 - price`) plus a conservative fee bound based on Kalshi's general taker
fee `ceil_to_cent(0.07 x C x P x (1-P))` but rounded up **per contract**:
`C x ceil(0.07 x P x (1-P))`. Kalshi rounds each *fill* up, so a whole-order
ceiling can be beaten by partial fills; `ceil(c x a) <= c x ceil(a)` makes the
per-contract form cover any split. It's an *estimate that errs high*: maker
fees and some markets' multipliers are lower. The size cap,
the daily counter, the cash check and prepare's `estimated_cost_usd` all use
it — don't reintroduce an inline `count * price / 100` anywhere.

**The checks run at CONFIRM, and the spend is reserved before the POST.**
`kalshi_prepare_order` runs `check_order` as a fast-fail only. The
authoritative gate is `SafetyController.reserve_order`, called by
`kalshi_confirm_order` right before the POST: it re-runs every check against
the limits in force *now* (so an order prepared before an operator tightened a
limit is judged by the tighter limit) and debits the daily counter in the same
atomic step (no `await` between check and debit). This is the same
reserve-then-release shape as combo creation, for the same reasons: recording
after success let N prepared orders all pass a daily cap only one fit under.
Confirms are also serialized end to end (an `asyncio.Lock` across the balance
read and the POST), because the cash-reserve check is read-remote-then-act;
cancel/decrease don't take that lock. The reservation is released ONLY on an
unambiguous refusal of the first send (a 4xx; a 429 also keeps the token for a
retry). On a timeout, transport error, 3xx/5xx or cancellation the order may
exist, so the reservation **and the pending entry** are kept: retrying the
same `confirmation_id` resends the identical body with the same
`client_order_id` and does not reserve again, and the error tells the agent to
check `kalshi_get_orders` first. A first-send 408 or 425 counts as ambiguous
too. Reservations carry the **UTC day** they were charged to
(`OrderReservation`): a retry after midnight is reserved again against the new
day's counter (full daily check — otherwise day 2 could place its cap plus the
retried order), and `release_order` never credits a previous day's reservation
to today. A retry also re-runs the per-order caps and the cash floor against
the limits and balance in force now — including the daily cap: today's total
(which already includes the order) must not exceed the cap in force, so an
operator clamp-down after the first send stops the resend. An order checked
just before UTC midnight is counted on the day it was checked even if its POST
lands after midnight — every dollar is still counted against some day's cap.
The day counter only rolls forward, so a clock stepping back across midnight
can't reset it. For the cash floor, unknown-outcome orders are tracked in a
ledger separate from the pending map, kept until the end of the following UTC
day or until resolved, since one may hold cash after its token expires.
A *refused retry* also keeps the reservation —
Kalshi rejects a duplicate `client_order_id` when the first send landed, so a
4xx there proves nothing. Over-reserving is the acceptable failure here;
under-reserving is not. The pending map is capped at 100 live entries.

All are operator-configurable. The defaults are conservative on purpose —
fork-and-adjust to your risk tolerance.

**Runtime adjustment (without a redeploy).** The env vars set the *hard
ceiling*. The `kalshi_set_safety_limits` operator tool can tighten any of
the four limits at runtime. By default it can **only tighten relative to the
limit's CURRENT effective value** (`SafetyController.set_limits`,
direction-aware: the three caps may only go down, `cash_reserve_usd` may only
go up). This is the fail-closed property: a runtime actor or bug — including
the trading model itself, which can call the tool — can shrink the risk
envelope but never widen it, not even back toward the env ceiling. Relaxing a
runtime-tightened limit requires the operator opt-in
`MCP_ALLOW_RUNTIME_LIMIT_LOOSENING=1` (default `0`); even then a limit can
**never be loosened past its env ceiling** — the env value is the absolute
loosest setting, and raising it means changing the env var and redeploying.
The limits in force vs. their ceilings (and `safety_limits_loosening_allowed`)
are visible via `kalshi_get_environment` and the `kalshi://environment`
resource. Non-finite values (`NaN`/`inf`) are
rejected on every path — on a write, on load from the store, and on the
env ceilings themselves — since they would otherwise slip past the
`<`/`>` comparisons and silently disable a cap.

**Undoing a tighten with loosening off.** Either set
`MCP_ALLOW_RUNTIME_LIMIT_LOOSENING=1`, redeploy, and call the tool (setting a
limit back to its ceiling clears the override; unset the flag again
afterwards), or restart the server without the override: with the default
in-memory store a restart alone reverts to the env ceilings; with
`MCP_REDIS_URL` the override is reloaded on boot, so first reset its Redis key
to an empty record — `SET kalshi-mcp:safety-limits '{}'` for the default
`MCP_REDIS_COLLECTION_PREFIX` (`kalshi`), `SET kalshi-mcp:<prefix>:safety-limits
'{}'` otherwise — and then restart. Write `{}` rather than deleting: a deleted
namespaced key falls back to the legacy shared record on the next boot.

The tool is gated by `MCP_ALLOW_RUNTIME_LIMIT_TUNING` (default on). Set it
to `0` to not register `kalshi_set_safety_limits` at all — useful on a
shared HTTP deploy where allowlisted users shouldn't be able to re-tune
the safety envelope; limits then change only via env var + redeploy.

**Persistence.** Runtime overrides live in a `LimitsStore`
(`safety.py` / `safety_store.py`). The default is in-memory — a restart
reverts to the env ceilings. When `MCP_REDIS_URL` is set (the same Redis
the OAuth proxy can use), a Redis-backed store persists overrides across
restarts/redeploys, so a "fast clamp-down" sticks. Two invariants hold
the safety line: (1) only the *sparse* set of fields that differ from the
ceiling is stored, and on load each is **re-clamped to the current env
ceiling** — so a stale/corrupt stored value can only ever tighten, never
loosen, and raising an env ceiling takes effect for any field not actively
tightened; (2) the in-memory update always succeeds even if the store
write fails (the emergency clamp-down is never blocked by a Redis blip).
The key is namespaced by `MCP_REDIS_COLLECTION_PREFIX`, except that the
default prefix keeps the legacy name `kalshi-mcp:safety-limits` — renaming
it would drop every live clamp on upgrade, and a lost tightening is a
loosening. A non-default prefix reads the legacy key as a tighten-only
fallback while it has no record of its own, and copies what it finds into
its own key (best-effort, `SET NX`) so another deployment resetting the
legacy key can't later drop the inherited clamp; `clear` writes `{}` (not a
delete) there so a reset isn't resurrected by that fallback. Don't
"simplify" any of these.
Caveat: persistence is single-replica-coherent (write-through + load-on-
boot); if you scale past one instance, a mid-life change won't reach other
replicas until they restart.

**Combo (parlay) creation has its OWN gate.**
`kalshi_create_combo_market` (`tools/multivariate.py`) POSTs to
`/multivariate_event_collections/{ticker}` to materialize a combo market
ticker. Read the distinction carefully before "tidying" it:

- It **places no order and commits no money.** Kalshi requires a combo to be
  created once before it can be looked up or traded; risk arrives later, via
  the normal order path. So it is gated on `MCP_ALLOW_COMBO_CREATION`
  (default **0**), NOT on `KALSHI_TRADING_ENABLED`. Coupling it to the money
  flag would mean a read-only scout couldn't build parlays at all, which is
  precisely the posture we want that capability in. `ComboCreationDisabledError`
  is a distinct type from `TradingDisabledError` so the two gates can't be
  confused.
- When the flag is off the tool is **not registered at all** (same pattern as
  `kalshi_set_safety_limits` under `MCP_ALLOW_RUNTIME_LIMIT_TUNING=0`), so a
  read-only deploy doesn't advertise the capability to the model.
- The scarce resource is **Kalshi's 5000-creations-per-WEEK account quota**,
  not dollars, so it gets its own counter — `SafetyController._combo_creations`,
  bounded by `MCP_MAX_COMBO_CREATIONS_PER_DAY` (default 100). Do NOT merge it
  into the USD daily counter; they measure different budgets. Like the spend
  counter it is in-process and resets on restart: it bounds a runaway loop
  within a session, it is not a durable ledger.
- The slot is **reserved before the POST and released only on an unambiguous
  4xx** — not counted afterwards. Check-then-await-then-record leaves the whole
  round trip between the check and the increment, so concurrent calls all read
  the same count and every one passes a ceiling only one should have. And a
  timeout or 5xx is ambiguous: Kalshi may well have created the combo, and a
  timeout is precisely what triggers the retry loop this ceiling exists to
  bound, so an ambiguous outcome must cost budget. Don't "simplify" it back to
  record-on-success.

This is the one write tool that deliberately does NOT follow the
"build an `OrderIntent`, call `safety.reserve_order` before the POST, generate
an idempotency key" contract in "How to add a new tool" —
there is no price, count, or cash flow to check. It follows the analogous
shape (`safety.reserve_combo_creation()` before the wire call;
`safety.release_combo_creation()` only when it is certain nothing was
created, never on a timeout or 5xx once the POST is in flight) and
pre-flights the leg set
against the collection's own `size_min`/`size_max`/`is_all_yes` rules, which
Kalshi otherwise rejects with an opaque 400. That contract still binds every
order-placing tool without exception.

A fourth gate fires at startup when HTTP transport is used
(`cli.py:_enforce_http_auth_policy`, every refusal a clean `Startup failed:`
line, never a traceback):
**`http` transport refuses to start without OAuth configured** unless
`MCP_ALLOW_INSECURE_HTTP=1` is explicitly set. An unauthenticated HTTP
trade server is a serious footgun; the policy fails closed. Specifically:

- A **partial** OAuth config (1 or 2 of `GITHUB_CLIENT_ID` /
  `GITHUB_CLIENT_SECRET` / `MCP_BASE_URL`) raises `ConfigError` on HTTP. It
  used to silently mean "no OAuth". On stdio it only warns (stdio never uses
  OAuth, `GITHUB_CLIENT_ID` is a generic name, and `./.env` is auto-loaded).
- OAuth on HTTP requires `MCP_ALLOWED_GITHUB_IDS` and/or
  `MCP_ALLOWED_GITHUB_LOGINS`.
- `MCP_ALLOW_INSECURE_HTTP=1` with a **complete** OAuth config is ignored
  with a loud WARNING — OAuth wins. Deliberately not a refusal: a prod deploy
  still carrying the flag from DEPLOY.md's Phase A would otherwise fail its
  next redeploy. With a *partial* OAuth config it refuses (as above). With
  no OAuth but `MCP_ALLOWED_GITHUB_*` set (a shared local `.env`) it runs and
  warns that the allowlist isn't enforced — there's no identity to check.
- Insecure HTTP on a non-loopback `--host` refuses unless
  `MCP_ALLOW_INSECURE_PUBLIC_BIND=1` is also set — the Docker image binds
  `0.0.0.0`, so a containerized no-auth deploy needs both flags.
- Insecure HTTP always gets `http_guard.HostOriginGuard` (DNS-rebinding
  protection): `Host`, and `Origin` when present, must be a loopback name,
  any `127.0.0.0/8` literal (matching what the bind check accepts), or listed
  in `MCP_ALLOWED_HOSTS`, else 421/403. Values with control characters are
  rejected before parsing. It is deliberately NOT
  installed with OAuth on — a rebinding page can't obtain a bearer token, and
  Render forwards the public hostname as `Host`.

See [DISCLAIMER.md](DISCLAIMER.md) for the full risk disclosure. The
safety controls reduce blast radius but don't eliminate it.

---

## OAuth proxy (HTTP-transport only)

`src/kalshi_mcp_server/oauth.py` wraps the FastMCP server with a
`GitHubProvider` OAuth proxy when relevant env vars are set:

- `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `MCP_BASE_URL` — required
  to enable the proxy (all three or none; a partial set refuses to start
  on HTTP)
- `MCP_ALLOWED_GITHUB_IDS` and/or `MCP_ALLOWED_GITHUB_LOGINS` — at least one
  required for HTTP transport. The proxy lets anyone with a GitHub account
  authenticate; `RestrictGitHubUsersMiddleware` refuses every MCP request
  from a caller whose numeric id (token `sub` claim, set by FastMCP's
  `GitHubTokenVerifier` from GitHub's `/user`) is not in the id list AND
  whose `login` is not in the login list. Prefer ids: a login can be renamed
  and the freed name re-registered by someone else.
- `MCP_JWT_SIGNING_KEY` — stable key for proxy-issued JWTs (generated
  per-process if unset, invalidating tokens on restart; **required** when
  `MCP_REDIS_URL` is set, and also the material the storage-encryption key
  is derived from)
- `MCP_REDIS_URL` — persistent DCR client storage (optional; in-memory
  if unset, requires reconnect after each redeploy)
- `MCP_REDIS_COLLECTION_PREFIX` — collection namespace for this
  deployment (default `kalshi`), also applied to the safety-limit override
  key. Give every server sharing a Redis DB a distinct value; changing it
  is a keyspace move, so treat it like a key rotation
- `MCP_ALLOW_PLAINTEXT_REDIS` — `MCP_REDIS_URL` must be `rediss://` (or
  `redis://` to loopback, or `unix://`); any other cleartext URL is a
  startup `ConfigError` unless this is `1`. It exists for private-network
  Redis (Render Key Value's internal URL), not for the internet.

Stdio transport ignores all of these (a partial OAuth set only logs a
warning there). Local stdio clients (Claude Desktop, Claude Code,
Cursor) authenticate trivially — the MCP client itself is the operator.

**The allowlist hooks `on_request`, not `on_call_tool` — don't narrow it.**
The original tool-only hook let any GitHub user who completed the OAuth flow
`resources/read` `kalshi://balance` / `positions` / `orders` / `environment`
and list the whole surface. `on_request` wraps every request FastMCP routes
through middleware (`initialize`, `tools/*`, `resources/*`, `prompts/*`), so
new resources are covered by default. Refused tool calls raise `ToolError`
(the model sees a normal failed call); everything else raises `McpError`
(code `-32003`). It is installed **only on HTTP + OAuth**: on stdio
`get_access_token()` is always `None`, so it would refuse every local
request whenever the env file happens to carry `MCP_ALLOWED_GITHUB_*`.

**Both Redis consumers share `redis_client.py`.** `build_redis_client`
(resilience kwargs below), `validate_redis_url` (scheme policy) and
`collection_prefix` are used by the OAuth store *and* `safety_store.py`. The
safety store used to call bare `Redis.from_url` and so ran without any of the
settings below; don't give either consumer its own client again.

**The session-token expiry (`kalshi_get_environment`, issue #80) comes from the
raw incoming bearer JWT — NOT from `get_access_token()`.** Under `GitHubProvider`
the `AccessToken` that `get_access_token()` returns has `expires_at=None` (GitHub
OAuth tokens don't expire) and no `exp` in `claims` — so the obvious read
surfaces nothing on prod (the original #80 miss shipped exactly that). The
expiry that matters lives on the short-lived FastMCP reference JWT claude.ai
presents in the `Authorization` header (issued with `exp` in `jwt_issuer.py`,
TTL tracking the ~8h GitHub-App session). `exchange.py:_session_token_expiry`
recovers it via `get_http_headers(include={"authorization"})` (the helper strips
`authorization` by default) and decodes the bearer with **`verify_signature=False`
on purpose**: the proxy middleware has already cryptographically validated the
token before any tool runs, this is a read-only health signal (not an auth
decision), and verifying here would couple us to FastMCP's unexported JWT key
derivation. It fails open (`{}`) on stdio / non-JWT / missing-`exp`, and rejects
non-finite `exp` before `int()` (same NaN/inf fail-closed rule as `safety.py` —
otherwise it would raise and take the whole tool down). Don't "simplify" it back
to reading `expires_at`/`claims["exp"]` — that's the inert path.

**`health_check_interval` on the Redis client is load-bearing — don't
strip it.** On the `Redis.from_url` path, `Connection.__init__` ends up
with `Retry(NoBackoff(), 0)` and `health_check_interval=0` — no liveness
check and zero retries. (`Redis.__init__`'s `retries=10` default does not
apply on this path; check with `pool.make_connection().retry.get_retries()`
rather than reading the signature.) A managed Redis that drops idle TLS
connections — Upstash does — then makes the next pooled use raise
`ConnectionError: Error UNKNOWN while writing to socket. Connection lost.`
Setting the interval is what removes that.

Be precise about the rest, because two reviewers have already misread it:

- `socket_keepalive` and `socket_connect_timeout` match redis-py 8's own
  defaults. They're pinned so the guarantee survives the `redis>=5.0.0`
  floor, not because they change behavior today. `socket_timeout` is the
  one that genuinely matters across that floor — older releases default it
  to `None`, where a blackholed connection blocks `read_response` forever.
- `REDIS_RETRIES` is **1 on purpose.** redis-py applies the retry policy at
  three nested layers (`execute_command`, `connect`, `check_health`), so the
  attempt count multiplies to roughly `(retries + 1) ** 2` TLS connects per
  command. At 8 store ops inside `exchange_refresh_token` (~10 for the whole
  `/token` request), `retries=3` turns a Redis
  outage into a multi-minute hang on an OAuth request. Raising it trades a
  real availability regression for very little.
- The retry covers a **single command** on a fresh connection. It does not
  make rotation atomic — there's no transaction, so a process death or an
  outage longer than the budget still strands the connector.

Why any of it matters: when the upstream issues a refresh token, claude.ai
refreshes periodically and each refresh **rotates** the refresh token with
one-time-use enforcement — the proxy deletes the old refresh JTI *before*
persisting the new refresh metadata. A failure inside that sequence strands
the client with a refresh token the server has no record of, killing the
connector until a human reconnects. For unattended cron/routine consumers
that's a silent outage.

Don't quote a refresh cadence without checking which branch applies: the
upstream's own `expires_in` wins whenever present, and FastMCP's 1h
`DEFAULT_ACCESS_TOKEN_EXPIRY_SECONDS` is only the fallback for an IdP that
omits it. A GitHub App with "Expire user authorization tokens" enabled (the
GitHub config that issues refresh tokens) sends its own `expires_in` — 8h at
time of writing — so rotation is a few times a day. A classic OAuth App, or a
GitHub App with expiration off, returns no refresh token and never rotates.

`tests/test_oauth.py` pins each kwarg and drives `Retry.call_with_retry`
with the real configured policy, proving it survives one transient failure
and gives up after the budget. Read that as covering the *policy*, not the
send/reconnect path — the calls use a hand-written coroutine, and nothing
simulates a blip mid-rotation. That path stays unverified.

**Supplying `client_storage` opts out of two things FastMCP does for you.
Both are re-applied by hand in `_build_client_storage` — don't unwrap them.**
The store is `FernetEncryptionWrapper(PrefixCollectionsWrapper(RedisStore))`:

- **Encryption at rest.** FastMCP wraps storage in `FernetEncryptionWrapper`
  only when `client_storage is None`, so handing it a store silently
  persisted `UpstreamTokenSet` — the live upstream access + refresh tokens —
  as plaintext JSON. We re-apply it via the wrapper's own
  `source_material=`/`salt=` overload, which runs PBKDF2 at 1.2M iterations.
  Use that overload, not `fernet=` with a hand-derived key: the stretching
  is the point, since `MCP_JWT_SIGNING_KEY` is an operator-supplied string
  and a single-hash derivation would let anyone with Redis read access
  brute-force a weak one offline. It also keeps us off FastMCP's unexported
  `jwt_issuer.derive_jwt_key`, which could move on any minor release
  above our `fastmcp>=3.2.4` floor. (FastMCP's own refresh tokens were never the
  exposure: only their SHA-256 is stored, as a key.)
  The wrapper is subclassed via `_strict_encryption_wrapper_class()` to
  **reject values lacking the `__encrypted_data__` marker.** The stock one
  returns them as-is, which would let anyone with Redis *write* access plant
  an accepted plaintext record — an attacker-chosen `ProxyDCRClient` with its
  own `redirect_uris`, say — without ever knowing the key. Don't unwrap that
  back to the plain `FernetEncryptionWrapper`. Collection and key names are
  still plaintext, and encryption remains confidentiality; the subclass is
  what supplies the integrity half.
- **Collection isolation.** The store's `default_collection` is inert —
  FastMCP passes its own names (`mcp-oauth-proxy-clients`,
  `mcp-refresh-tokens`, …) to each adapter, and those are identical in every
  FastMCP OAuth-proxy server. Without `PrefixCollectionsWrapper`, two
  servers sharing a Redis DB land in one keyspace and resolve each other's
  registrations and JTIs. The prefix is what makes one shared Redis safe —
  give each deployment a distinct `MCP_REDIS_COLLECTION_PREFIX`.

Consequence worth knowing: `MCP_REDIS_URL` now **requires**
`MCP_JWT_SIGNING_KEY`, and `_build_client_storage` raises `ConfigError`
without it. That combination was already broken — an unset signing key is
generated per process, so every restart invalidated all issued tokens and
the persistent store bought nothing — and it leaves no stable secret to
derive a storage key from. Failing closed beats encrypting with a key that
dies with the process.

---

## Deployment contracts

A few invariants the deployed image needs to honor. If you change any
of these in a refactor, check that they still hold.

- **HTTP must bind to `0.0.0.0`** when containerized. The CLI defaults
  to `127.0.0.1` (safe for local dev), so the **Dockerfile must
  override via `CMD ["--host", "0.0.0.0"]`**. Without this, hosted
  deploys return 502 — the gateway can't reach a localhost-only bind.
- **The published image must include `[oauth]` extras.** The Dockerfile
  installs with `uv sync --locked --no-dev --extra oauth`. Without the
  extras, the OAuth proxy crashes on import when `MCP_REDIS_URL` is set.
- **The image installs from `uv.lock`, never a fresh resolve.** `--locked`
  installs the exact hash-checked set CI tested and fails the build if the
  lock is stale. Don't go back to `uv pip install ".[oauth]"` — it ignores
  the lock, so every release silently shipped whatever was newest on PyPI
  that day. The project itself is installed `--no-editable` (an editable
  `.pth` would point at `/app/src`, absent from the runtime stage). Base
  images and the `uv` image are pinned by tag **and** digest; bump both
  together (`docker buildx imagetools inspect <image>:<tag>`, index digest).
- **The Dockerfile's `ENTRYPOINT` runs as a non-root user** (uid 10001).
  Don't add steps that require root after the `USER app` directive.
- **The release workflow tags both `:vX.Y.Z` and `:latest`** so image-
  deploy hosts on `:latest` pick up new versions automatically.

These contracts are part of the test surface only indirectly (the
Render deploy is the integration test). When in doubt, smoke-test
against Render before tagging a release.

---

## How to add a new tool

1. Create a module under `src/kalshi_mcp_server/tools/`, e.g.
   `discovery.py`.
2. Define a `register(server: FastMCP) -> None` function that uses
   `@server.tool` to declare each tool.
3. Import + call your `register` from `tools/__init__.py:register_all_tools`.
4. Add a unit test under `tests/` that exercises the happy path with a
   mocked Kalshi response (use `httpx.MockTransport` or similar). **Never
   hit the real Kalshi API in tests.**
5. Update README.md's tool list.

Tool naming convention: `kalshi_<verb>_<noun>`, lowercase, snake_case.
Examples: `kalshi_search_markets`, `kalshi_get_balance`, `kalshi_place_order`.

**Bake parameter constraints into the type, not just the body.** When a
param has a fixed accepted-value set or a numeric range, encode it in the
signature so it surfaces in the tool's JSON-Schema (`inputSchema`) and the
client/LLM is steered to valid values at generation time:

- discrete values → `Literal[...]` → emits a JSON-Schema `enum`
  (e.g. `action: Literal["buy", "sell"]`, `period_interval: Literal[1, 60, 1440]`).
  An *optional* enum is `Literal[...] | None` — the `enum` then nests under
  `anyOf` (still honored).
- numeric bounds → `Annotated[int, Field(ge=1, le=1000)]` → emits
  `minimum`/`maximum` (e.g. every `limit`, `limit_price_cents` 1–99).

This is **steering, not enforcement**: per the MCP spec the *server* MUST
validate inputs and `inputSchema` is advisory. The schema steers the model
and lets schema-aware clients reject early, but a direct `.fn` caller (and
our own tests) bypass Pydantic, so where it matters keep a runtime check.
"Where it matters" is the key distinction:

- **Safety-relevant / state-mutating params** (anything on the order write
  path — `count`, `limit_price_cents`, `action`, `side`, …): the runtime
  guard is **mandatory and authoritative**. NEVER let the schema bound be
  the only enforcement — `safety.check_order` / the `_validate_*` helpers
  must still run and must remain the source of truth. The schema bound is
  additive, never substitutive.
- **Benign read / pagination params** passed straight through as Kalshi
  query args (`limit`, `depth`, `scan_limit`, …): the schema steers and
  Kalshi itself is the backstop (it 400s or clamps). A redundant local
  guard is optional here; don't add guard-bloat for read knobs.

Two things that deliberately stay *unconstrained* in the schema, so a future
contributor doesn't "helpfully" add a `Literal`/range and break them:

- **CSV multi-value params** (`status`, `count_filter`) accept
  comma-separated values (`"open,closed"`), which a `Literal` enum can't
  express — leave them free `str` and document the accepted tokens in the
  docstring.
- **Direction-relative limits** (`kalshi_set_safety_limits`' USD knobs) are
  validated tighter-only against env ceilings in `SafetyController`, not by a
  fixed range, so `ge`/`le` doesn't fit.

Also: constraints that span *multiple* params (e.g. the candlestick
≤5000-candle window cap, `(end_ts - start_ts) / (period_interval * 60)`)
can't be expressed in JSON-Schema at all — those are runtime-only with an
actionable error message. And don't put strategy/computed values in a
constraint; just the API's own accepted ranges.

Order-placing tools (anything that puts money at risk) MUST:
- Call `safety.assert_trading_enabled()` at the top
- Build an `OrderIntent` (its `worst_case_cost_usd()` is the only cost formula)
- Generate a client-side idempotency key, and reuse it on any retry
- Call `safety.reserve_order(intent, current_cash_usd=...)` immediately
  before the wire call — passing a fresh cash balance whenever the active
  `cash_reserve_usd` is non-zero — and `safety.release_order(...)` only when
  Kalshi unambiguously placed nothing. Never record spend after success
  instead: that is check-then-await-then-record, which concurrent or
  pre-prepared orders slip past (the old `record_order_committed` was removed
  for that reason). See "Safety model".

**The order write family is on Kalshi's V2 `/portfolio/events/orders` path,
and the request shape is YES-centric (issue #83).** Kalshi retired the old
`POST /portfolio/orders` create path (deadline 2026-05-06 — it now `410`s
"switch to the V2 endpoints"), taking order placement fully down on prod until
migrated. The current paths: create `POST /portfolio/events/orders`, cancel
`DELETE /portfolio/events/orders/{id}`, decrease
`POST /portfolio/events/orders/{id}/decrease` (its `reduce_by` is now a
FixedPointCount **string**). Get-order is the exception — it stayed on the
legacy read path `GET /portfolio/orders/{id}`, so don't "consistency-fix" it
onto the events path.

The V2 body is the load-bearing risk. It is single-book YES-centric: `side` is
`bid` (buy YES) / `ask` (sell YES), `price` is the YES price in fixed-point
dollars, and a NO order has **no native representation** — you convert it to
the YES side at the complement (buy NO @ X¢ = sell YES @ (100−X)¢; sell NO @ X¢
= buy YES @ (100−X)¢). `_v2_side_and_price_cents` / `_build_v2_order_body` do
this and are unit-tested for all four action-by-side quadrants because getting
the inversion wrong turns a "buy NO" into a "buy YES" — a completely different
real-money bet. The intuitive yes/no+buy/sell+cents model is preserved for the
operator and the safety layer; the converter runs only at confirm time. Three
V2 fields carry residual uncertainty that only a live **demo** prepare→confirm
can settle (this environment has no demo creds): the `count` string format, the
`self_trade_prevention_type` default (`taker_at_cross`), and the market-order →
`immediate_or_cancel` mapping.

**Don't alarm on `kalshi_get_balance`'s `portfolio_value` (issue #81).** Kalshi
defines it as the value of OPEN POSITIONS only — legitimately `0` on a flat
account, NOT "drained." The tool now adds a computed `total_value` (=
`balance` + `portfolio_value`); key funded/drained checks on `balance` (cash)
or `total_value`, never on `portfolio_value` alone.

A state-mutating tool that risks NO money still needs a gate and a budget
slot reserved before the POST — just not this one.
`kalshi_create_combo_market` is the worked example; see the combo-creation
note in "Safety model" for why it has its own flag and its own counter
rather than reusing the order contract. Adding a second such tool means
following that shape, not weakening the order contract to fit.

---

## How to add a new resource

1. Create a module under `src/kalshi_mcp_server/resources/`.
2. Register URI handlers via `@server.resource("kalshi://...")`.
3. Resources should be cheap to read repeatedly — cache where it makes
   sense (e.g. event metadata that rarely changes).
4. Live resources backed by WebSocket data subscribe lazily on first read.

URI scheme: `kalshi://<noun>[/<id>][/<subresource>]`. Examples:
- `kalshi://balance`
- `kalshi://markets/KXFED-26MAR19-B5.25`
- `kalshi://markets/KXFED-26MAR19-B5.25/orderbook`

---

## Discovery / market-listing gotchas

Hard-won lessons from running scan agents against prod. The discovery
tools encode these; don't regress them.

- **Every list tool needs a projection AND a bound — the market tools aren't
  special.** The #1 failure mode here is blowing the caller's context, and it
  is not limited to markets. Confirmed live: `GET /series` does not paginate
  and one category (Economics) returned **556KB**; `GET
  /multivariate_event_collections` at `limit=3` returned **312KB** because each
  collection carries an 863-entry `associated_event_tickers` universe. So
  `kalshi_get_series_list` projects to a field whitelist + caps to top-`limit`
  by volume (the endpoint has no `limit`, so it's a client-side cut after
  fetch), and the combo-collection tools drop the universe arrays for an
  `associated_event_count` by default. When you add a tool that lists or
  fetches Kalshi objects, ask "how big is this on prod, unfiltered?" — a mock
  fixture is tiny and will not warn you. Give it a projection default and a
  size bound before it ships, not after a live blowup.
- **Two projection axes on `kalshi_get_markets`.** `compact` is a
  *blacklist* (`_VERBOSE_MARKET_FIELDS`) — preserves forward-compat as
  Kalshi adds fields. `minimal` is a *whitelist* (`_MINIMAL_MARKET_FIELDS`)
  — bounds worst-case payload size for `KXMVE…` combo markets, whose bulk
  lives outside the blacklist (`custom_strike`, `mve_selected_legs`, long
  `*_sub_title`s). Prefer `minimal` for listing/scanning. The same
  projection applies to nested markets on the event tools, and
  `kalshi_get_event` defaults `compact=True` because it nests markets by
  default. NOT `minimal`: the whitelist drops `floor_strike` / `cap_strike` /
  `strike_type` / `result`, which consumers read off bucket markets, so it
  stays opt-in there. Precedence:
  `fields` > `minimal` > `compact` > full. `fields` is validated once, up
  front (`_validate_fields`): a blank whitelist raises before any request in
  every tool — never silently ignored, never after a scan.
- **Combos dominate the default listing.** A bare `status=open` page is
  mostly multivariate combos with empty/one-sided books. Kalshi has **no
  server-side sort**, but it does have `mve_filter` (`exclude`/`only`).
  `kalshi_get_markets(mve_filter="exclude")` de-noises server-side;
  `kalshi_find_liquid_markets` layers a windowed, volume-ranked shortlist
  on top (be honest about the window — it reports `scanned`).
- **`liquidity_dollars` is always `0.0000`** (even on deep books). Don't
  reintroduce it into curated views or gate on it; rank/assess via the
  orderbook + `volume_24h_fp` / `open_interest_fp`.
- **Event ticker ≠ market ticker.** An event ticker passed where a market
  ticker is expected fails silently (404, empty book, empty list). The
  tools call `_event_hint` on the failed path to raise an actionable error
  naming the real market tickers. `_event_hint` must **fail open** (return
  None on any error) so it never masks the caller's original problem. Its
  negative cache stores only DEFINITIVE answers (a 404, or an event with no
  markets) — never a 429 / 5xx / timeout, which would suppress a real hint for
  the whole TTL.
- **Orderbook levels ascend by price, and BOTH sides are bids.** The best
  level is the LAST element, not the first. `GET /markets/orderbooks` (the
  batch endpoint, up to 100 tickers) has **no `depth` parameter** — unlike
  the single-market one, which takes 0-100 — so `kalshi_get_orderbooks`
  truncates client-side and MUST slice `[-depth:]`. Verified live: a full
  book's last `yes_dollars` entry equals the market's `yes_bid_dollars` /
  `yes_bid_size_fp`, and the single-market endpoint at `depth=3` returns
  exactly the last three entries in the same ascending order. Slicing
  `[:depth]` would hand every scan lens the *worst* levels — dust orders —
  and nothing would visibly break. Don't "fix" it.
- **Batch reads must clamp their local token cost to the bucket capacity.**
  Kalshi bills batch ops per item, so `kalshi_get_orderbooks` debits
  `10 x len(tickers)` — but `TokenBucket.acquire` *rejects* any cost above
  capacity outright, and on the Basic tier 25 items (250) exceeds the
  200-token read budget. Unclamped, every large batch raised `RateLimitError`
  locally and silently degraded to the per-ticker fallback. Relatedly, that
  fallback re-raises `RateLimitError` instead of catching it: answering "you
  are going too fast" with N more requests is how a soft limit becomes a hard
  one.
- **Market objects carry no `series_ticker`.** It exists only as a query
  *filter* (confirmed in the API reference and against a live prod response).
  `kalshi_get_series_summary` therefore DERIVES the series from the ticker
  prefix per Kalshi's `SERIES-EVENTSUFFIX-OUTCOME` convention. That's a
  convention, not a contract — the tool says so in its docstring rather than
  presenting derived series as authoritative.
- **The batch candlestick cap is candles x TICKERS, not candles.**
  `GET /markets/candlesticks` takes up to 100 tickers and returns at most
  10,000 candles TOTAL across all of them, so a window that is perfectly legal
  for one market is 5x over budget for five.
  `market_data.py:_validate_batch_candlestick_window` runs the single-market
  guards first and then this multiplication; don't collapse the two, and keep
  the message that names how many markets the window affords.
- **Forecast percentiles are 0-9999, not 0-100.** The median is 5000. Passing
  50 is *legal* and silently means the 0.5th percentile — a wrong answer, not
  an error — which is why the docstring leads with the scale and the validator
  only enforces the hard bounds. `period_interval=0` (5-second bars) is legal
  on that endpoint and ONLY that one. The window SIZE is not enforced
  locally: Kalshi documents no period cap for this endpoint, and a guessed
  hard cap could refuse requests Kalshi accepts. Instead
  `_LIKELY_MAX_FORECAST_PERIODS` (5000, ASSUMED from the candlestick cap;
  `ceil`, 0 counted as 5s — a week at 0 is ~121k) only steers the diagnosis:
  an OPAQUE 400 ("bad request") on a window above it says "window likely too
  large" plus how to shrink it, otherwise the "may not publish forecasts"
  hint. A 400 with a specific Kalshi message passes through untouched.
- **`custom_strike`'s three columns are PARALLEL ARRAYS — index is the only
  thing linking them.** Two different ways of destroying that have already
  shipped here, both caught in review, so use `_split_csv_positional` and
  nothing else:
  1. **Never de-dupe** (`_parse_fields` does — it's a *field whitelist*
     helper, where a repeat is a caller mistake). A real all-YES combo's sides
     column is `"yes,yes,yes…"`; de-duped it collapsed to one element, failed
     the length-alignment check, and returned every leg with `side: null`
     while still reporting `resolvable: true`.
  2. **Never drop interior empties.** Filtering `if part.strip()` deletes an
     empty field and shifts every later value up an index. If that makes the
     filtered length coincidentally match the ticker column, alignment
     *passes* and legs get the WRONG side — strictly worse than the null a
     mismatch produces, and it round-trips into `kalshi_create_combo_market`
     as a parlay betting the wrong direction. Only TRAILING empties are
     dropped; alignment is decided on positional length.

  The regression tests use REPEATED values and RAGGED columns on purpose — the
  original tests used `"yes,no"`, where both bugs are invisible.
- **Tickers interpolated into a URL path go through `_validate_path_ticker`,
  not just `_validate_ticker`.** Paths are built with f-strings and the signed
  canonical message is rebuilt the same way, so a separator in a ticker sends
  the request somewhere other than what was signed. Two layers, both needed:
  a charset allowlist (blocks `/`, `?`, `#`, whitespace), AND an explicit
  all-dots check — `.` is legal *inside* a ticker (`…-B5.25`), so the charset
  pass alone let a bare `.` or `..` through, and those are dot-SEGMENTS httpx
  resolves away (`.` collapses to the LIST endpoint). Rejecting beats
  escaping.

  The validators live in **`tools/_validation.py`** (shared across tool
  modules; `discovery.py` re-exports them for back-compat, so existing
  `from …tools.discovery import _validate_ticker` imports still resolve — new
  code should import from `_validation`). The core is
  `_validate_path_segment(value, name, kind)`; `_validate_path_ticker` is a thin
  alias. **Every model-supplied value interpolated into a request PATH now uses
  it** — `order_id` (order cancel/decrease/get), `collection_ticker` (combo
  GET/POST), and every ticker/event/series path site in discovery + market_data
  + multivariate, plus `_event_hint` (which `kalshi_get_markets` can reach with
  an unvalidated `tickers` value). `order_id` is the one that mattered most:
  `auth.py` strips the query before signing, so an `order_id` containing `?`
  would otherwise yield a *signature-valid* request carrying caller-chosen query
  params. Query-param values (not path segments) are httpx-encoded and don't
  need this. Reuse `_validate_path_segment` for any new path interpolation.
- **Combo legs live on the MARKET, not on the collection.**
  `/multivariate_event_collections/{ticker}` describes the *universe* a combo
  may be built from (`associated_event_tickers`, `size_min`/`size_max`,
  `is_all_yes`) — it cannot tell you which legs a specific auto-generated
  combo selected. Those come from the market object's `mve_selected_legs`
  (structured, authoritative) or its `custom_strike` parallel-CSV fallback.
  When the CSV columns don't line up, `kalshi_get_combo_legs` nulls `side`
  rather than guessing, and when neither source exists it returns a
  structured `resolvable: false`. It must never fall back to splitting the
  combo's title string — that's the lossy thing the tool exists to replace.
- **Full-sweep paging is budgeted, and the budgets are late-bound.**
  `_scan_markets_excluding_mve(scan_all=True)` is capped by request count,
  wall clock, and total markets; whichever binds first is reported as
  `stopped_by` so `complete` is never a guess. The three defaults resolve
  from the module constants *inside* the function, not in the signature — a
  def-time default would freeze them and silently ignore any override.
- **Candlesticks 400 on two silent footguns** (`market_data.py:_validate_candlestick_window`,
  confirmed live). (1) `period_interval` accepts **only `1` / `60` / `1440`**
  (minute/hour/day) — `5`, `240`, etc. return an opaque `400 bad request`
  that an agent loops on. It's now a `Literal[1, 60, 1440]` enum in the
  schema *and* a runtime check. (2) A window may span at most **5000
  candles** — `(end_ts - start_ts) / (period_interval * 60) <= 5000` — or
  Kalshi 400s; this is cross-param so it's runtime-only, with a message
  telling the caller to widen the interval or narrow the window. Don't
  regress either guard, and don't re-add `5`/`240` to the docstring.

---

## Testing conventions

- **No real account data in fixtures.** Mock everything. The CI runner
  has no Kalshi credentials and PRs from forks have no secrets exposure.
- **Generate RSA keys at test time**, don't commit a PEM. `conftest.py`
  provides an `rsa_private_key` fixture.
- **Async tests** use the `asyncio_mode = "auto"` setting in
  `pyproject.toml` — just write `async def test_...` and pytest handles
  the rest.
- **Cover the canonical-message contract carefully** — `test_auth.py`
  checks query-string stripping, method casing, and timestamp inclusion
  precisely because these are the parts most likely to drift.

---

## Reviewing changes in this repo

A short checklist for anyone — human or agent — reviewing a diff here. The
author-conflict rule applies: if you wrote the code, the reviewers must be
independent fresh-context agents.

- **Validation is dual-layer — check both layers exist where they should.**
  Tool params with a fixed value set or numeric range carry a JSON-Schema
  `enum`/`minimum`/`maximum` (steering), AND a runtime check where it matters.
  For safety / state-mutating params (the order write path) the runtime guard
  (`safety.check_order`, the `_validate_*` helpers) MUST be authoritative —
  the schema bound is additive, never the sole enforcement. Flag any
  security-relevant bound that lives only in the schema. (See "How to add a
  new tool" for the full rule, including the CSV / direction-relative
  carve-outs.)
- **Candlestick guards** (`market_data.py:_validate_candlestick_window`):
  `period_interval` ∈ {1, 60, 1440}; window ≤ 5000 candles via `ceil` (the
  comment explains why — it's live-verified; don't "simplify" to `floor`/`//`).
  Both must reject *before* any HTTP call — the wiring tests assert
  `calls == []`.
- **No real API calls or account data in tests** — mock everything
  (`httpx.MockTransport`), generate RSA keys at test time.
- **Run it:** `uv run pytest` and `uv run pre-commit run --all-files` must be
  green before the PR, and re-run after any further commit.

---

## Git author identity (recommended, not enforced)

The maintainer uses a **GitHub noreply email** for commits in this
repo, to keep real email out of public commit metadata. Contributors
are welcome to follow the same convention but are not required to:

```bash
# Derive your noreply email from your GitHub numeric ID (no UI hunting):
NOREPLY=$(gh api user --jq '"\(.id)+\(.login)@users.noreply.github.com"')

# Then, in your fork or local clone, scope it to this repo only:
git config user.email "$NOREPLY"
git config user.name  "$(gh api user --jq .login)"
```

The format is always `<numeric-id>+<username>@users.noreply.github.com`.
You can also enable **"Keep my email addresses private"** at
https://github.com/settings/emails — that toggles broader privacy
behavior on your account and unlocks the related
**"Block command line pushes that expose my email"** option, which
GitHub will refuse pushes whose most-recent commit author matches
your real email. The UI on that page doesn't display the constructed
noreply directly, so use the `gh api` snippet above.

Whatever email you commit under will appear in the public commit log
— keep that in mind.

---

## What NOT to commit

- Real or test `.pem` files. Generate keys on demand in fixtures.
- `.env`, `.envrc`, or any file with real values.
- Account-specific data (your subaccount IDs, your portfolio balances).
- Personal thresholds tuned to your risk (use the env-var defaults).
- Recorded API responses with real account IDs (anonymize first).
- Personal notes / strategies / scratchpads — those go in
  `CLAUDE.local.md`, which is gitignored. A template exists at
  `CLAUDE.local.md.example`.
- Tokens or webhook URLs of any kind.

The pre-commit hook (`detect-secrets`) blocks most of this. The CI
secret-scan job (`gitleaks`) is a second line of defense. Both can be
bypassed locally — discipline is the actual safeguard.

---

## What's deliberately NOT in this server

- **FIX protocol.** Kalshi supports it for institutional users. This
  server is for the REST + WS surface only.
- **Trading strategies / signal generation — with ONE documented,
  opt-in exception.** This server exposes the Kalshi API. The decision of
  *what* to trade belongs in a separate program that consumes this MCP;
  keeping that separation makes the server trustable and fork-able. The
  exception is `kalshi_score_markets` (`tools/scoring.py`, added
  2026-09-20): a read-only, opt-in ranking aid that scores liquid markets
  by apparent edge via Jev (TypeSafe's fast typed-decision model) so a
  trading loop can score many markets cheaply and escalate only the top
  few. Be honest about what it is: unlike `kalshi_fetch_external_data`
  (a pure *transport* exception that moves bytes and delimits them as
  untrusted, leaving judgment to the consumer), this tool *forms an
  opinion* — the `_EDGE_CRITERIA` / question set in `scoring.py` are a
  small strategy component now versioned inside the server. That genuinely
  crosses the line; it's allowed only because it is read-only and fenced so
  a default clone is unaffected:
  - **Registered only when `MCP_ALLOW_JEV_SCORING=1`** (default off, not
    advertised to the model when off) — same registration-gate pattern as
    `kalshi_create_combo_market` / `kalshi_set_safety_limits`.
  - **It places no orders and commits no money** — it imports nothing from
    the order/safety write path, and its only Kalshi traffic is the same
    `GET /markets` scan `kalshi_find_liquid_markets` already does.
  - **Jev is an enhancement, never a dependency.** Self-gated behind
    `TYPESAFE_API_KEY`; with no key (or on ANY Jev failure — 402/429/other
    non-2xx, network, timeout, malformed answer, or sub-threshold
    confidence) it falls back to a deterministic liquidity/spread heuristic
    with `jev_scored=false`. The whole fan-out is also wall-clock-bounded
    (degrade, don't block); a 429 immediately short-circuits the rest of
    the batch (queued calls fall back unsent) and trips a short
    process-global back-off (capped so a bad env can't disable Jev
    ~forever); Jev bodies are read with `Accept-Encoding: identity` and a
    64KB cap before parsing (`tools/_bounded_read.py`), so an oversize or
    compressed-bomb response degrades to `oversize`; genuine failures are
    logged once per scan.
  - **Why it's here rather than in the consumer** (a weaker version of the
    `kalshi_fetch_external_data` egress argument): the egress-restricted
    claude.ai cloud-routine environment can't reach `api.typesafe.ai`
    directly; this server (unrestricted egress, already a connector) can.
    Weaker because the consumer is itself a model that could score locally,
    so the real justification is egress-plus-batching convenience, not
    necessity. Decision notes: no `typesafe-sdk` hard dependency
    (plain REST over the existing `httpx`); only PUBLIC market data enters
    the Jev `state` (no account data / balances / secrets); the key is
    sent only to an https, no-userinfo, default-port host, and the
    untrusted Jev response is allowlisted (`side` in {yes,no,pass},
    `probabilities` projected to those keys with finite floats) rather than
    passed through; the Score `criteria`
    is an ordered array and the returned `score` runs `0..(N-1)`,
    normalized to `0..1` (checked against the live TypeSafe docs; the demo
    prepare-confirm-style live check that would fully settle it isn't
    available here). Forks that don't want this surface leave the flag off,
    or delete the module + its registration line — nothing else depends
    on it.
- **Non-Kalshi data feeds — with ONE documented exception.** The rule
  stands: this server exposes the Kalshi API, and strategy/signal
  concerns live in the programs that consume it. The exception is
  `kalshi_fetch_external_data` (`tools/external_data.py`, added
  2026-07-10): a read-only, GET/https-only, exact-host-allowlisted
  fetch of a handful of public data APIs (Polymarket, NWS, Open-Meteo,
  Tennis Abstract, Deribit public). It exists because the claude.ai
  cloud-routine environment that consumes this server cannot egress to
  those hosts, and this server — already attached to every routine as
  a connector, running with unrestricted egress — is the only channel
  that reaches them. Decision notes: a single generic allowlisted tool
  was chosen over N typed per-feed tools (one operator, tiny call
  volume; the runtime allowlist + GET-only is the load-bearing control
  either way, and N typed tools would 5× the surface to review); no
  wildcard content hosts are allowlisted (a raw.githubusercontent.com
  entry was removed in review); fetched bodies are delimiter-wrapped
  UNTRUSTED data, with a fresh random nonce in both markers per call (the
  primary defence — don't go back to fixed marker strings) plus in-body
  neutralization as depth: on an NFKC, format-char-stripped view, any
  `untrusted…external…data` with non-alphanumeric separators and any 3+ run
  of `<`/`>` is rewritten in the original text (`_neutralize_markers`; it
  does not cover cross-script homoglyphs — keep the docstring/README claims
  exactly in sync with what it does); the size cap
  applies to DECODED bytes via `Accept-Encoding: identity` plus the bounded
  reader in `tools/_bounded_read.py` (httpx's default gzip decoding inflates a
  whole chunk before any cap); the 45s wall clock also covers the wait for a
  concurrency slot; DNS rebinding is an accepted, documented residual.
  Forks that don't want this surface can delete the module + its
  registration line — nothing else depends on it.
- **Multi-user tenant isolation.** The server's identity is the
  operator's Kalshi key — there is one trading account per running
  process. `MCP_ALLOWED_GITHUB_IDS` / `MCP_ALLOWED_GITHUB_LOGINS` control
  *who can use the server*, not *which Kalshi account they hit*. Adding multi-user support
  (different Kalshi keys per logged-in GitHub user) would require a
  significant architectural change.

---

## Useful references

- Kalshi docs index: https://docs.kalshi.com
- LLM-readable docs index: https://docs.kalshi.com/llms.txt
- Auth + first request: https://docs.kalshi.com/getting_started/api_keys
- Rate limits: https://docs.kalshi.com/getting_started/rate_limits
- WebSocket quickstart: https://docs.kalshi.com/getting_started/quick_start_websockets
- Model Context Protocol spec: https://modelcontextprotocol.io
- FastMCP: https://github.com/jlowin/fastmcp
