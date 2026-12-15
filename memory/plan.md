# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-15 (pre_market ~07:15 ET, Tue)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | — |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | — |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**0 planned buys / 0 planned sells / 0 conversions. Book FLAT (0/8, 100% cash), equity $94,946.98.** Carried to `market_open`: place NO orders (nothing in the buy table; MUST NOT open any position absent from this plan).

**Gates (all passed):**
- `/v2/clock` is_open=false (pre-market by design), next_open 2026-12-15T09:30 ET → opens TODAY, not a holiday → proceed.
- **RECONCILIATION 0/0 PASS:** Alpaca `/v2/positions`=[] (count 0) MATCHES portfolio.md FLAT (live table 0 data rows; VRT row inside an HTML comment, closed −8% hard stop 2026-11-02); `/v2/orders?status=open`=[] (no orphan stops). Account ACTIVE, trading_blocked=false, account_blocked=false; equity $94,946.98, cash $94,946.98 (100%), long_mv $0, buying_power $379,787.92, balance_asof 2026-12-14.
- **Universe cache FRESH** (273 rows, screened 2026-12-13, expires 2026-12-20) → consumed read-only, no re-screen.

**Session posture — both overlays bind the same tightening (stricter cap = 2):**
- **PEAD ELEVATED_BAR + FRESH** (pead_health.md computed 2026-12-13, expires 2026-12-20; realized_health_60d_pct **−2.014%**, health_sample_n **284**, health_ok=false) → raise EPS-surprise threshold to **>20% for ALL sectors** + cap **max 2 new positions**.
- **REGIME BEAR:** pead_health snapshot spy_close $705.29 < 200MA $733.24 (spy_above_200ma=false) → bear rule independently imposes >20% all-sectors + max 2/wk. Stricter (lower) new-position cap = **2**. Neither overlay halts; high-conviction setups clearing the higher bar still trade.
- **Macro-deferral:** NOT triggered as a separate tightening (overlays already at the >20%/max-2 ceiling).
- Weekly new buys 0/2 (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02; no fills since).
- DRY_RUN: **false**.

**Why 0 buys — no in-universe or active-watchlist name cleared the >20%-EPS-surprise + positive-reaction + outside-3-day-earnings + clean-regulatory gate (last-30-day signal window ≈ since 2026-11-15):**
- December is a reporting lull (FactSet 2026-12-11: only ~3 S&P 500 Q4-season positive surprises so far; the Q4 wave reports in January). Recent December universe reporters all failed the bar:
  - **ADBE** (IT, Dec-9 AMC): adj EPS $6.38 vs ~$6.33 = **+0.8%** ≪ >20%; **NEGATIVE reaction −6.2%** on weak FY27 guide (~$1B below cons, subscription growth guided ~3%) + Bernstein-style downgrades → threshold + step-f fail. DROP.
  - **COST** (Consumer Staples, Dec-10): diluted EPS $5.66 vs ~$4.95 cons = ~+14% headline, **but ~$0.26 one-time (IEEPA tariff refund + $153M 401(k)-dividend tax benefit)**; ex-items ~$5.40 ≈ +9%; stock **−1.38%** day-of. Sub-bar + earnings-quality + negative reaction. DROP.
  - **ORCL** (IT): fiscal Q2'27 — no confirmed clean >20% beat with a positive reaction; AI-capex concern overhang; not a qualifying PEAD setup. DROP.
  - **SNPS** (IT/EDA, Dec-8 AMC): +8.9% reaction, EPS surprise mid-single-digit (prior run ~+5–7%) ≪ >20%. DROP.
  - **ULTA** (Consumer Disc, Dec-3): ~+4.8% EPS, guide midpoint below consensus, modest ~+6% pop ≪ >20%. DROP.
  - **MU** (IT/semi): fiscal Q1'27 **not yet reported** (~Dec-17) → no post-earnings signal + pre-earnings event risk → ineligible.
- **MRVL** (ONLY active watchlist name, IT/semi): Q3 FY27 reported 2026-12-01 (EPS +0.9%, −3.5% sell-the-news) is now ~14d old and already failed on magnitude + negative reaction in prior runs; Q4 not yet reported. No fresh qualifying signal. DROP.
- Carry-forward universe drops do not re-qualify: DELL (+40–43% EPS but step-h.ii BIS "Remote Access to Advanced Semiconductors" export-control flag issued 2026-11-16 + DRAM/NAND margin break + −9.3% sell-the-news); CRM (exactly +20.0%, not >20%, + −10.9% AH); AVGO (+2.6% EPS + semi→BIS); REGN (Q3 2026-10-30 now >30d stale); NVDA (delayed 10-Q + material-weakness disclosure). All sub-bar / negative / regulatory-flagged.

**Shortlist:** none reached the a–i deep-research scoring stage — no tradeable name cleared the >20% EPS-surprise + positive-reaction prerequisite under the BEAR + ELEVATED_BAR overlay (per MUST-NOT, cannot score ≥6 without full a–i). Earnings re-verification (step 4) and halt/trading-status check (step 4b) therefore N/A (empty shortlist).

**Regulatory scan (step h):** N/A — no candidate reached the shortlist. (Carry-forward context: DELL/AVGO BIS export-control were prior-session drop reasons, not plannable names today.)

**Watchlist flag (step 2):** **CHWY** (Chewy, Consumer Discretionary) added to `watchlist.md` as `status: pending_review`. Q3 FY2026 (reported 2026-12-09): adj EPS $0.39 vs $0.37 cons = **+5.4%** (below the >20% bar — a guidance/buyback-driven move, not an EPS-surprise setup), net sales $3.375B +8.3% YoY (organic +6.4%), **RAISED FY sales guide to $13.56–13.59B** + adj-EBITDA-margin outlook to 6.75–6.8%, **+$1.25B buyback authorization**; stock popped sharply (~+18–28% depending on source). Non-S&P-1500-cache + non-watchlisted → compelling catalyst flagged for human review; **human-only to set status: active**. (Supersedes the 2026-12-10 "log only" note, which deferred on ambiguous reaction magnitude; figures now verified.) NOT tradeable until a human sets it active.

**Sanity-check vs strategy.md:** 0 buys → all caps trivially satisfied (cash 100% ≥ 10% floor; concurrent 0/8 ≤ 8; new 0/2 ≤ 2 under BEAR+ELEVATED_BAR; no sector exposure). Defensive all-cash posture held since VRT −8% stop exit 2026-11-02.

**Carry-forward flags (human):** portfolio.md bloat (~548KB accumulated audit comments, exceeds single-read limit) — recurring human-trim flag (NOT auto-trimmed; needs human sign-off). trade_log.md VRT buy+sell rows carry commit_sha `<pending>` — human backfill. Doc discrepancy: pre_market.md/market_open.md "(currently 11%)" vs strategy.md Max position size = 20% — strategy.md wins per CLAUDE.md (moot, 0 buys). Recurring market_close early-fire schedule pattern — schedule-timing flag for human.
