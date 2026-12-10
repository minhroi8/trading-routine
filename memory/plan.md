# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-10 (pre_market ~07:20 ET, Thu)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No in-universe or active-watchlist name cleared the ELEVATED_BAR+BEAR gate (>20% EPS surprise ALL sectors + positive post-earnings reaction + outside 3-day earnings window + clean regulatory scan). See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8, 100% cash) since VRT −8% hard-stop exit 2026-11-02 — no open positions, nothing to exit. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**pre_market 2026-12-10 → 0 planned buys, 0 planned sells, 0 conversions. Book FLAT (0/8, 100% cash), equity $94,946.98.**

**Gates:**
- `/v2/clock` is_open=false (pre-mkt 07:15 ET); next_open **2026-12-10T09:30 ET = opens TODAY, not a holiday** → proceed.
- **RECONCILIATION 0/0 PASS:** Alpaca `/v2/positions=[]` (count 0) MATCHES portfolio.md FLAT (live table 0 data rows; the VRT row is inside an HTML comment, closed −8% hard stop 2026-11-02). Account ACTIVE, trading_blocked=false, equity/cash $94,946.98 (100%), long_mv $0, buying_power $379,787.92, portfolio_value $94,946.98.
- **Universe cache FRESH** (276 rows, screened 2026-12-06, expires 2026-12-13) → no re-screen.

**Overlay / regime:**
- **PEAD posture ELEVATED_BAR + FRESH** (pead_health.md computed 2026-12-06, expires 2026-12-13; `realized_health_60d_pct` **−2.605%**, `health_sample_n` **210**, health_ok=false) → raise EPS-surprise bar to **>20% for ALL sectors** + cap **new positions at 2** for this session. Overlay governs NEW entries only — never exits.
- **REGIME BEAR (live recompute):** SPY 2026-12-09 close **$724.61 < 200-day MA $735.19 = −10.58 (IEX, n=200)**; pead_health snapshot agrees (spy_above_200ma=false). Bear-regime rule (>20% all sectors + max 2 new/wk) coincides with ELEVATED_BAR; stricter new-position cap = **2**; neither halts. Macro-deferral rule MOOT (not evaluated separately — already at >20%-all). Weekly new 0/2 (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02; no fills since).
- DRY_RUN **false** (strategy.md) — but moot this session (0 orders; pre_market never trades regardless).

**Candidates researched & DROPPED (none reached a–i scoring ≥6; none cleared >20% EPS + positive reaction + outside-3-day + clean regulatory):**
- **AVGO** (IT/semiconductor, universe) — reported **Dec-9 AMC** (now outside the 3-day pre-earnings window): non-GAAP EPS **$3.91 vs $3.81 est = +2.6% surprise** ≪ >20%; rev $35.44B +97% YoY (+1.6% beat); strong AI guide (Q1'27 rev $38.7B vs $37.2B est; FY27 AI outlook raised $115B→$125B), $20B buyback; stock **+4% AH** (positive). **DROP** — EPS surprise +2.6% fails the >20% earnings bar; and as a semiconductor with heavy China-AI exposure it triggers the mandatory step-h.ii **BIS export-control** scan (Nov-16 "Addressing Remote Access to Advanced Semiconductors" interim final rule, within 30d) → EXPORT CONTROL RISK → drop regardless of a–g.
- **ADBE** (IT/software, universe) — reported **Dec-9 AMC**: adj EPS **$6.38 vs ~$6.33 cons = +0.8% surprise** ≪ >20% (one outlet put cons $6.09 → +4.8%; still ≪ 20%); rev $6.87B +11% YoY (+0.6% beat). **DROP** — sub-bar EPS AND **NEGATIVE reaction ~−5.6% to −6.2% AH** on weak FY2027 guide (~$1B below consensus) + ARR miss (9.5% vs 10.2% target); Bernstein DOWNGRADE Buy→Hold, PT $373→$215. Fails threshold + step-f drift.
- **SNPS** (IT/EDA, universe) — reported **Dec-8 AMC**: Q4 non-GAAP EPS **$4.42 vs ~$4.12–4.21 cons = +5.0–7.3% surprise** ≪ >20% (the "+50%" is YoY growth, not surprise); rev $2.612B +16% YoY (~in-line); FY27 guide above cons; record ~$14B backlog; **+6–7% reaction** (positive). **DROP on threshold** — EPS surprise well under the >20% ELEVATED_BAR bar; quality caveat: FY26 FCF +$400M vs guide on customer-payment timing pulled from FY27, plus Ansys-aided revenue strength.
- **MU** (IT/semiconductor, universe) +~11% Dec-9 — **non-earnings** move (federal-funding buyback restriction lifted), not a fresh PEAD beat; plus Bernstein downgrade (noted Dec-8) + semi→BIS → **DROP** (no earnings signal).
- **Carry-forward drops (do not re-qualify):** **DELL** +40–43% EPS but step-h.ii BIS export-control flag + DRAM/NAND margin-break + −9.3% sell-the-news; **CRM** exactly +20.0% (not >20%) + −10/−11% sell-the-news; **REGN** Q3 reported 2026-10-30 = **41d → outside 30-day window** (stale) + extended near ATH (chase-guard rejected 12+×); **NVDA** delayed 10-Q + material weakness in financial-reporting controls; **VEEV** +2.6% & −8.6% AH; **KR** +6%; **HPE** ~+11%; **TGT** +3.4%; **DE** Q4 EPS MISS; **CPRT** EPS MISS; **ULTA** +3.5–4.8% & guide midpoint < cons.

**Active watchlist:** only **MRVL** is `status: active` — Q3 FY27 (Dec-1 AMC) EPS $1.11 vs ~$1.10 = +0.9% ≪ >20%; Q4 guide raised but −3.5% sell-the-news + Lumentum $115B dilution overhang + semi→BIS → EPS-exempt guide path fails on negative reaction → **DROP**. All other watchlist rows are `pending_review` (human-gated) → not plannable.

**Field (FactSet):** Q3 season essentially done (~84% reported, aggregate EPS surprise ~2.7% — weakest in 4+ years; avg beat stock ~+0.8% around report = beats not drifting, consistent with ELEVATED_BAR weak realized PEAD). Clean >20%-EPS + positive-reaction + clean-regulatory in-universe setups remain essentially absent. COST reports ~Dec-10/11 (inside 3-day window → ineligible); ORCL ~Dec-14 (not yet reported); SNPS/LULU/GME already covered.

**Watchlist flags (step 2 — compelling non-universe/non-active catalyst → pending_review + Discord flag; NOT tradeable until human sets active):**
- **AVAV** (AeroVironment, Industrials/defense-drones) — reported fiscal Q2 2027 (~Dec-8/9) beat **+ RAISED guidance**; stock **+31–33% Dec-9** (CNBC-confirmed guidance raise). Absent from the S&P 1500 universe cache AND not previously watchlisted → **ADDED pending_review**. ⚠ Industrials = strategy.md-deprioritized (requires >20% EPS AND streak≥2); snippet-level evidence only (exact Q2 EPS/rev surprise, streak, drift, RS, analyst-conviction, insider, full a–i NOT run). Human must verify index/liquidity/price gates + sector caveat before setting active.

**Non-universe observed, NOT added (log only — sibling-restraint; pending_review backlog ~30 unactioned):** **CHWY** (Chewy, Cons Disc) fiscal Q3 (Nov-1) adj EPS $0.39 (vs $0.32 PY), net sales $3.38B +8.3% YoY, adj EBITDA above guide, +$1.25B buyback — surged intraday but **"profits taken into close"** (reaction magnitude ambiguous; CNBC did not flag it a standout) and no verifiable consensus-beat % → log only. **MOD** +23% (Samsung acquisition — M&A, not PEAD, non-universe); **NAVN** +18% (non-universe travel SaaS); **LULU** −7% (weak Q4 guide); **MU** buyback-news (above).

**Regulatory flags:** AVGO semiconductor → BIS "Remote Access to Advanced Semiconductors" export-control risk (drop reason); DELL BIS (carry-forward drop reason). No shelf-reg/BIS flag on any scored/plannable name (none scored).

**Sanity-check:** 0 buys → all caps trivially satisfied (cash 100% ≥ 10% floor; concurrent 0/8 ≤ 8; new-this-week 0/2 ≤ 2 under ELEVATED_BAR+BEAR; no sector concentration). `market_open` MUST NOT open any position absent from this plan.

**Carry-forward flags (human):** ⚠ portfolio.md ~534KB bloat (recurring human-trim flag — NOT auto-trimmed, needs sign-off). ⚠ trade_log.md VRT buy+sell rows carry commit_sha `<pending>` (human backfill). ⚠ Doc discrepancy: pre_market.md/market_open.md "(currently 11%)" parenthetical vs strategy.md Max position size = **20%** — strategy.md wins per CLAUDE.md (moot this session, 0 buys). ⚠ Recurring market_close early-fire schedule pattern. Defensive all-cash posture held since 2026-11-02.
