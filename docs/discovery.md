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
