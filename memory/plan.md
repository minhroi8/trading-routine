# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-21 (pre_market, Monday)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | — |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none — book FLAT, 0/8 positions)_ | — | — |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**Regime / overlays (both tighten to the same gate).**
- **SPY 200-day regime: BEAR.** Live Alpaca IEX bars: SPY last close $727.31 (2026-12-18) vs 200-day MA $735.87 → −$8.56 below → bear regime per `strategy.md` regime gate (max 2 new/week, EPS surprise >20% for ALL sectors).
- **PEAD signal-health posture: ELEVATED_BAR (FRESH).** `pead_health.md` computed 2026-12-20, expires 2026-12-27; `realized_health_60d_pct = -1.754%`, `health_sample_n = 368`, `health_ok = false`. Raises EPS-surprise threshold to >20% for ALL sectors and caps new positions at 2 for this session. Governs NEW entries only — never exits/midday, and only tightens.
- Combined effect this session: **EPS surprise must be >20% for every sector; max 2 new positions.** Universe cache FRESH (283 tickers, screened 2026-12-20, expires 2026-12-27) — consumed read-only, not re-screened.

**Result: 0 planned buys, 0 planned sells, 0 trailing conversions.** Book is FLAT (0/8 positions, 100% cash, equity $94,946.98) → no exits possible; no `strategy.md` exit criteria can have fired.

**Why no buys — no tradeable name cleared the >20% EPS-surprise bar with a clean positive reaction (last-30-day fundamentals signal):**
- **MU** (IT, universe) — Q1 FY27 (Dec-17 AMC): adj EPS beat only ~4% ($39.93 vs ~$38.4 cons); stock FELL ~4–7% AH on guidance/margin concerns. Fails >20% bar + negative reaction. DROP.
- **ACN** (IT, universe) — Q1 FY27 (Dec-17): EPS surprise ~3% ($4.06 vs $3.93); **CUT** FY27 diluted-EPS guidance on ~2% FX headwind. Fails >20% bar + guidance cut. DROP.
- **MRVL** (IT, universe + the only `status: active` watchlist name) — Q3 FY27 (Dec-1): adj EPS $1.11 vs $1.10 consensus = ~1% surprise; mixed-to-negative reaction (sold off AH / −5% premarket per sources). Fails >20% bar. (IT/semi → would also require a BIS export-control scan if it had cleared.) DROP.
- **NKE** (Cons. Disc., universe) — Dec-18: revenue miss, −6.7%. DROP.
- **CTAS** (Industrials, universe) — low-single-digit EPS surprise; Industrials needs >20% + streak ≥2 even in NORMAL regime. DROP.
- **CCL** (Cons. Disc., universe) — Dec-18: Q4 EPS slight miss + weak 2027 guidance (dividend hike/record bookings insufficient); not a clean beat-and-raise, no >20% surprise. DROP.
- The standout December >20% beats (KMX +59.7%/+7% day, DKS, JBL +22.5%, SAIC, AVAV, FIVE +31%, S +22%, CROX, HAS +55.9%, AA +23.8%, CLF +27%, AAON +45.6%) are all on `watchlist.md` as **`status: pending_review`** (human-gated) and/or NOT in the S&P 1500 universe cache (KMX, FDX, etc.) → **not tradeable this session.** `pre_market` MUST NOT set a watchlist ticker to `active` (human-only).

**Watchlist flags:** none added — every compelling non-universe December catalyst is already captured on `watchlist.md` (pending_review). No new out-of-universe catalyst surfaced in the overnight sweep.

**No regulatory scans run** (step h) — no candidate survived to the shortlist/scoring stage, so steps a–i were not reached for any name.

**Carry-forward housekeeping (human):** `portfolio.md` bloat (~580KB of accumulated audit comments, exceeds single-read limit) — recurring human-trim flag (NOT auto-trimmed; needs human sign-off). `research_log.md` oldest rows (2026-12-04, ~17d) past the 14-day window — rotation is `market_close`'s job (pre_market scope is append-only). Doc discrepancy: `pre_market.md`/`market_open.md` say "(currently 11%)" for max position size vs `strategy.md` = 20% — strategy.md wins per CLAUDE.md (moot today, 0 buys). DRY_RUN: false (live mode; pre_market never trades regardless).
