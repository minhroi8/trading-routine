# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-24 (pre_market ~07:05 ET, Thu — Christmas Eve HALF-DAY, early close 13:00 ET; mkt CLOSED Fri 12-25)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| JBL | 62 | 305.00 | 280.60 | **Score 7/10** (Signal 3/3, Momentum 1/3, Confirmation 2/2, Risk 1/2). IT/EMS (Information Technology), S&P 500, in 283-row universe. Q1 FY27 (reported 2026-12-16 AMC): **non-GAAP EPS $4.96 vs ~$4.05 cons = +22.5% surprise** (clears the >20% ELEVATED_BAR/BEAR bar); **revenue $12.5B +51% YoY = +13.5% beat**; **RAISED FY27 outlook — revenue ~$50.4B, core EPS ~$22.25 (vs ~$17.69 prior cons, +26%), AI rev ~$27.6B (+92%)**. Earnings **streak 3+ consecutive beats** (+1). Earnings-day **gap +1.4%** (12-16 close $287.27 → 12-17 open $291.37; full-day 12-17 reaction +7.3%) — gap <5% despite the large beat → confirmation −1. **Volume 2.33x** 20-day avg (12-17 reaction day) — strong institutional confirmation. **52-week high $427.19 on 2026-06-17 = 131 trading days ago, −29.2% off** (>90d → momentum downrank). **RS vs SPY −3.9pp** since 12-17 reaction (JBL −1.8% vs SPY +2.1%); last-5-session spread ≈ flat (−0.2pp) → negative drift, heavily downranked but stabilizing. **Sector XLK +4.0pp vs SPY (20-day)** → sector tailwind. Analysts: **UBS upgrade Neutral→Buy $430, BofA Buy→$440, JPMorgan $430→$440** (PT raises, 0 downgrades; Argus trimmed PT $475→$375 but kept Buy). Short interest ~2–3% (neutral). Insider: **3 execs sold 12-18 at ~$311** (routine post-pop selling; mild risk negative). Top risk: negative short-term drift in a negative-realized-PEAD BEAR tape + −29% off the 52wk high = judgment entry clearing the raised >20% bar the overlay is designed to let through; −8% stop ($280.60) caps max loss ≈1.6% of equity. **Regulatory — shelf-reg: CLEARED** (S-3ASR mixed shelf exists but drawn for a $1B senior-notes debt offering (2029/2033); company running a $1.5B buyback, $699M to treasury this quarter → net share count FALLING, no equity dilution; literal "active-S-3-exists" vs purposive "no-dilution" read flagged for human). **BIS: N/A** (EMS contract manufacturer, not a chip designer; indirect China/data-center see-through noted, no 2026 BIS action names Jabil). Next earnings ~mid-March 2027 (>3d ✓, step 4). Asset active+tradable, no halt (step 4b ✓). market_open: size ≤20% at live fill, recompute stop = fill × 0.92, defer if JBL opens > $305 (chase-guard). |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8, 100% cash) since VRT −8% hard-stop exit 2026-11-02; no open positions, no exit criteria fired. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

- **Session posture: BEAR regime + PEAD ELEVATED_BAR (both active, stricter cap = 2).**
  - SPY regime BEAR: live IEX SPY 12-23 close $734.48 < 200d MA $736.70 (−2.22; narrowing but still below). pead_health snapshot agrees (spy_close $727.39 < 200MA $731.55, spy_above_200ma=false).
  - PEAD posture **ELEVATED_BAR + FRESH** (pead_health.md computed 2026-12-20, expires 2026-12-27; **realized_health_60d_pct −1.754%, health_sample_n 368**, health_ok=false). → EPS-surprise bar raised to **>20% ALL sectors** + **max 2 new positions** this session. Overlay governs NEW entries only, never exits.
  - Macro-deferral MOOT (bar already at 20%).
- **Gates:** /v2/clock is_open=false (pre-open 07:05 ET), next_open 2026-12-24T09:30 ET → opens TODAY, not a holiday → proceed (half-day, early close 13:00 ET; Fri 12-25 Christmas CLOSED). **RECONCILIATION 0/0 PASS:** /v2/positions=[] MATCHES portfolio.md live table FLAT (0 data rows; VRT row inside HTML comment, closed −8% 2026-11-02); /v2/orders?status=open=[] (no orphan stops); account ACTIVE, trading_blocked=false, equity/cash $94,946.98 (100%), bp $379,787.92, balance_asof 2026-12-23. **Universe cache FRESH** (283 rows, screened 2026-12-20, expires 2026-12-27) → read-only, NOT re-screened. DRY_RUN: false (pre_market never trades).
- **Watchlist:** only MRVL status:active (all 34 others pending_review → human-gated, NOT tradeable). MRVL dropped (Q3 FY27 ~+0.9% surprise & −3.5% sell-the-news, now ~23d stale, no fresh signal).
- **Sizing (step 5):** equity $94,946.98 × 20% max = $18,989.40 → JBL 62 sh @ $305 = $18,910 (19.9% ✓ ≤20%). Max loss at −8% stop ≈ $1,513 (1.6% equity). (Routine text's "(currently 11%)" is superseded by strategy.md's 20% per CLAUDE.md.)
- **Sanity check (step 6):** cash floor → 80.1% cash after buy (≥10% ✓); max concurrent 1/8 ✓; max new-per-week 1/2 under ELEVATED_BAR+BEAR cap (trade_log 0 data rows = 0 buys this week; yesterday's JBL plan did NOT execute — market_open dark, 0 fills — so no slot consumed ✓); sector cap IT 19.9% < 30% ✓.
- **Shortlist outcome:** JBL the only candidate surviving a–i (7/10). DKS DROPPED step-f (drift −19.3pp vs SPY since 11-24 BMO, round-tripped to $126.96, 52wk high broken, Foot Locker drag). FIVE DROPPED step-f (drift −17.0pp vs SPY since 12-03, $207→$176, Q4 comp guide decel + freight margin drag). Both cleared >20% EPS but fail the drift/RS leg.
- **Regulatory flags:** JBL shelf-reg CLEARED with literal-vs-purposive flag for human (see thesis); BIS N/A. No DILUTION/EXPORT drop this session.
- **Watchlist flags:** NONE (no compelling catalyst on a ticker outside both universe and watchlist; December lull, 12-23 AMC / 12-24 overnight produced no new universe/active-WL earnings catalyst).
- **🚨 market_open NON-EXECUTION RISK (carry-forward, 8th week).** plan.md 2026-12-23 carried JBL (the first non-empty buy table in ~7 wks) and market_open did NOT run/execute (recurring DST/UTC cron-offset outage: fires pre-open → clock gate skips it before any commit); JBL traded below its limit all session but was never bought. **TODAY again carries a live JBL buy** → it will again NOT fill unless the human verifies/fixes the market_open cron or manually enters JBL within the >20%-bar / ≤20%-size / −8%-stop constraints (half-day: enter before 13:00 ET).
- **Carry-forward (human):** portfolio.md ~585KB bloat (needs trim/sign-off); trade_log VRT buy+sell commit_sha <pending> (backfill); DKS/FIVE watchlist pending_review rows now redundant (both in-universe) — housekeeping; recurring market_close early-fire + pre_market Fri-gap (same DST/cron family).
