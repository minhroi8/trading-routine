# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-22 (pre_market ~07:05 ET, Tue)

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

**0 planned buys / 0 planned sells / 0 trailing conversions. Book FLAT (0/8, 100% cash), equity $94,946.98.**

**Gates.** `/v2/clock` is_open=false (pre-market by design), next_open 2026-12-22T09:30 ET → opens TODAY, not a holiday → proceed. **Reconciliation 0/0 PASS:** Alpaca `/v2/positions`=[] (count 0) MATCHES portfolio.md live table FLAT (0 data rows; VRT row inside an HTML comment, closed −8% hard stop 2026-11-02); `/v2/orders?status=open`=[] (no orphan stops); account ACTIVE, trading_blocked=false, account_blocked=false, equity/cash $94,946.98 (100%), buying_power $379,787.92, long_mv $0. **Universe cache FRESH** (283 rows, screened 2026-12-20, expires 2026-12-27) → read-only, NOT re-screened.

**Session posture: BEAR + PEAD ELEVATED_BAR → EPS surprise >20% ALL sectors + max 2 new positions.**
- **Regime BEAR (live recompute):** SPY 2026-12-21 close $731.55 < 200d MA $736.16 (−4.61; IEX, last 200 of 266 daily bars). pead_health snapshot agrees (spy_close $727.39 < 200MA $731.55, spy_above_200ma=false).
- **PEAD posture ELEVATED_BAR + FRESH:** pead_health.md computed 2026-12-20, expires 2026-12-27; realized_health_60d **−1.754%**, health_sample_n **368**, health_ok=false. Overlay governs NEW entries only, never exits.
- Both overlays agree on the stricter cap = **2 new/week**. Macro-deferral MOOT (bar already at 20%; futures edging higher ahead of the Christmas-shortened week, not down >0.4%). Weekly new 0/2 (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02). DRY_RUN=false (moot — pre_market never trades).

**Watchlist:** only **MRVL** is `status: active` (all 33 other rows pending_review → human-gated, NOT tradeable). Tradeable set = 283-row universe + MRVL.

**Overnight/weekend news sweep (Dec 19–22).** December is a reporting lull — Q4 earnings wave begins January; this is a Christmas-shortened week. Only reporters this week are RFIL, PAYX (Tue BMO), KBH (Tue AMC) — none in-universe, none standout >20% clean beats. **No in-universe or active-watchlist name cleared the >20%-EPS-surprise + positive-reaction gate**, so no shortlist formed → steps a–i / earnings re-verify / halt-check N/A.
- **MRVL** (only active watchlist, IT/semi): last report Q3 FY27 (Dec-1) EPS ~+0.9% & −3.5% sell-the-news, now ~21d old; no fresh signal → DROP (sub-bar + stale).
- **In-universe recent reporters** (all previously vetted, remain non-qualifying): MU FQ1'27 ~+4% & reversed lower AH; ACN Q1'27 ~+3% & FY EPS guide CUT on FX; NKE revenue miss −6.7%; CTAS low-single-digit (Industrials also needs >20% + streak≥2); CCL Q4 slight miss + weak 2027 guide; ORCL ~+8% & reaction deteriorated; COST ex-items ~+9% & −1.38%; ADBE +0.8% & −6.2%; SNPS +5–7%; ULTA +4.8%; CRM exactly +20.0% (not >20%) & −10.9% AH; DELL +40–43% but **step-h.ii BIS export-control** drop + DRAM/NAND margin break + −9.3% sell-the-news; AVGO +2.6% + semi→BIS; REGN stale (>30d); NVDA governance/accounting overhang (disclosure controls concluded not effective, PwC opinion withdrawn).
- **All genuine >20% Dec beats are non-universe and/or watchlist pending_review** → not tradeable: KMX +59.7%, DKS +36.6%, JBL +22.5% (+35% week), SAIC ~+16%, AVAV +31–33%, FIVE +31%, S +22%, CROX +25%, HAS +55.9%, AA +23.8%, CLF +27%, AAON +45.6%.

**Regulatory scan (step h):** N/A — no candidate reached shortlist/scoring. (DELL/AVGO BIS "Remote Access to Advanced Semiconductors," issued 2026-11-16, remain carry-forward drop reasons; no plannable name today.)

**Watchlist flags:** NONE — no compelling catalyst on a ticker outside both the universe and the watchlist. (This week's RFIL/PAYX/KBH not compelling; the standout movers are already on the watchlist pending_review.)

**Field context (FactSet / Newsquawk):** Q3 season closed with aggregate EPS surprise ~2.7% (weakest 4+ yrs), avg beat stock ~+0.8% around report (beats not drifting — consistent with the ELEVATED_BAR weak-realized-PEAD reading). Clean >20% + positive-reaction + clean-regulatory in-universe setups essentially absent — consistent with the Dec-1 → Dec-21 run of 0-buy sessions.

**Sanity-check vs strategy.md:** cash floor 100% ≥ 10% ✓; max concurrent 0/8 ✓; new-per-week 0/2 (ELEVATED_BAR+BEAR cap) ✓; sector cap 0% ✓. No trims needed (empty plan).

**Carry-forward flags (human):** (a) portfolio.md bloat ~580KB / 300+ accumulated HTML-comment reconciliation logs — recurring human-trim flag (NOT auto-trimmed; needs sign-off); (b) trade_log.md VRT buy+sell commit_sha still `<pending>` (human backfill); (c) doc discrepancy: routines/pre_market.md line 99 sizing "(currently 11%)" vs strategy.md Max position size at entry = 20% → strategy.md wins per CLAUDE.md (moot, 0 buys); (d) recurring market_close early-fire (DST/UTC cron-offset) schedule-timing flag. Log rotation deferred to market_close (pre_market appends only); research_log oldest row 2026-12-07 now ~15d (>14d) → market_close rotation job.
