# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-17 (pre_market ~07:05 ET, Thu)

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
| _(none — no open positions)_ | — | — | — | — | — |

## Notes

**0 planned buys / 0 planned sells / 0 conversions. Book FLAT (0/8 positions, 100% cash), equity $94,946.98.** DRY_RUN: false (moot — pre_market never trades).

**Gates:**
- `/v2/clock` is_open=false (07:05 ET, pre-market by design), `next_open` 2026-12-17T09:30 ET → **opens TODAY, not a holiday → proceed** (pre_market.md gate 1).
- **RECONCILIATION 0/0 PASS:** Alpaca `/v2/positions`=[] (count 0) MATCHES portfolio.md FLAT (live table 0 data rows; the VRT row is inside an HTML comment, closed −8% hard stop 2026-11-02); `/v2/orders?status=open`=[] (no orphan stops); account ACTIVE, trading_blocked=false, account_blocked=false; equity/cash $94,946.98 (100%), buying_power $379,787.92, balance_asof 2026-12-16.
- **Universe cache FRESH:** 273 rows, screened 2026-12-13, expires 2026-12-20 → no re-screen.

**Session posture (overlays at ceiling): BEAR regime + PEAD ELEVATED_BAR → EPS surprise >20% ALL sectors + max 2 new positions.**
- **Regime BEAR (live recompute):** SPY 2026-12-16 close **$696.11 < 200d MA $735.47 = −39.36** (IEX, n=200). strategy.md bear-regime leg active (>20% all sectors + max 2/wk).
- **PEAD ELEVATED_BAR + FRESH:** pead_health.md computed 2026-12-13, expires 2026-12-20; realized_health_60d **−2.014%**, health_sample_n **284**, health_ok=false → raise EPS bar to >20% all sectors + cap new positions at 2.
- Both overlays agree on the stricter cap = **2**. Neither halts. Macro-deferral MOOT (overlays already at ceiling; S&P futures not down >0.4% per overnight sweep anyway).
- Weekly new 0/2 (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02; book FLAT since).

**Watchlist:** only **MRVL** is `active`; all other rows are `pending_review` (human-gated, cannot be planned). MRVL (IT/semi) Q3 FY27 (Dec-1 AMC) EPS $1.11 vs ~$1.10 = +0.9% ≪ >20% + −3.5% sell-the-news, now ~16d old (already failed on magnitude+reaction); no fresh signal → DROP.

**DROPS — no in-universe or active-watchlist name cleared the >20%-EPS + positive-reaction + outside-3-day-earnings + clean-regulatory gate:**
- **ORCL** (IT, universe) fiscal Q2 FY27 (Dec-14 AMC) — only fresh in-universe positive-reaction beat in the 30-day window: non-GAAP EPS **$2.04 vs ~$1.88–1.89 cons ≈ +8% surprise** (+3.6% vs $1.97 whisper); revenue **$22.1B +38% YoY** (beat ~$0.8B), Q3/FY guide raised. **DROP on threshold** (+8% ≪ >20%); reaction also deteriorating (+9.86% Dec-15 → ~−13% premarket Dec-17 on ~$24B cash burn / 2H-FY27 FCF ≈ −$5B / RPO-reset concerns). IT-but-not-semiconductor → BIS step-h.ii effectively N/A.
- **MU** (IT/semi, universe) reports **TODAY Dec-17 AMC** (2:30 pm MT call) → inside 3-day earnings window, NO post-earnings signal at 07:05 ET → **ineligible** (event risk, step 4). Q1 FY27 guide was $61.5B rev / ~$38.15 EPS; result not out pre-market.
- **NKE** (Consumer Disc, universe) reports **TODAY Dec-17 AMC** → inside 3-day window, no signal yet → ineligible.
- **ACN, CTAS** (both universe) report **TODAY Dec-17 BMO** → reporting today, no post-earnings signal at 07:05 ET pre-report → ineligible (also General Mills/FactSet non-universe BMO).
- **Carry-forward drops (do not re-qualify):** DELL (+40–43% EPS but step-h.ii BIS "Remote Access to Advanced Semiconductors" export-control flag 2026-11-16 + DRAM/NAND margin break + −9.3% sell-the-news); CRM (exactly +20.0%, not >20%, + −10.9% AH); AVGO (+2.6% EPS + semi→BIS); REGN (Q3 2026-10-30 now >30d stale, extended near ATH, chase-guard rejected 12+×); NVDA (CEO/CFO concluded disclosure controls NOT effective as of Oct-25 + PwC opinion withdrawn + fines "reasonably possible, potentially material" — governance/accounting overhang); COST (ex-items ~+9%, −1.38% day-of); ADBE (+0.8% & −6.2% weak FY27); SNPS (+5–7%); ULTA (+4.8%); CSCO (Dec-16 "comeback" is a price/commentary piece, not a fresh report — Cisco's Q1 FY27 print was ~mid-Nov, >30d).

**Non-universe observed (step 2):**
- **JBL (Jabil) → ADDED to watchlist pending_review + Discord flag.** Q1 FY27 (Dec-16 AMC) non-GAAP EPS **$4.96 vs $4.05 = +22.5% surprise** ($0.91 beat — **clears the >20% ELEVATED_BAR/BEAR bar**); revenue beat; **RAISED outlook**; stock **+8.8% premarket** (positive). Jabil is an S&P 500 EMS / AI-server-assembly name ABSENT from the 273-row universe cache and not previously watchlisted → likely a screen-source gap (same pattern as PAYC/NET/OKTA/SNOW/XYZ). **NOT tradeable until human sets status: active.** ⚠ Caveats for the human: if treated as Industrials (EMS), strategy.md needs >20% EPS AND 2+ consecutive beat streak (streak unverified); BIS export-control likely N/A (contract manufacturer, not a chip designer — verify in full a–i).
- **Log-only, NOT added (sibling-restraint; pending_review backlog ~30):** WOR (Worthington, +13–15% on a fiscal Q2 beat — Materials/cyclical where PEAD is historically weak; exact EPS surprise % unverified → log only); TTC (Toro +6.2% EPS ≪ 20%); ABM (+7.2% ≪ 20%); ORCL (in-universe drop above). Negative/ineligible: MLKN −17% (guide cut), LEN (big miss). Renishaw/Colruyt/SThree = non-US (out of scope).

**Regulatory flags (step h):** N/A — no candidate reached the shortlist/scoring stage. (DELL/AVGO BIS "Remote Access to Advanced Semiconductors" remain carry-forward drop reasons, but no plannable name today.)

**Watchlist flags:** JBL added pending_review.

Per MUST-NOT: cannot score any candidate ≥6 without completing full a–i; no name reached scoring. Earnings re-verify (step 4) + halt check (step 4b) N/A (empty shortlist).

**Carry-forward (human):** portfolio.md ~554KB bloat (recurring human-trim flag — needs human sign-off, NOT auto-trimmed); trade_log.md VRT buy+sell commit_sha still `<pending>` (human backfill); doc discrepancy pre_market.md/market_open.md "(currently 11%)" vs strategy.md Max position size 20% (strategy.md wins per CLAUDE.md; moot, 0 buys); recurring market_close early-fire / pre_market Fri-gap schedule-timing flag. Log rotation DEFERRED to market_close (pre_market appends only).
