# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-08 (pre_market ~07:16 ET, Tue)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No universe or active-watchlist name cleared the ELEVATED_BAR+BEAR >20%-EPS-all-sectors bar with a positive post-earnings reaction AND a passing regulatory scan. See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8, 100% cash) since VRT −8% hard-stop exit 2026-11-02 — nothing to sell. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — | No open positions → no stops to convert. |

## Notes

**pre_market 2026-12-08 (~07:16 ET, Tue) → 0 planned buys / 0 sells / 0 conversions. Book FLAT (0/8, 100% cash), equity $94,946.98.**

**Gates:**
- Gate 1 (clock): `/v2/clock` is_open=false (pre-mkt), next_open 2026-12-08T09:30 ET → opens TODAY, not a holiday → proceed.
- Gate 2 (reconciliation) **0/0 PASS:** Alpaca `/v2/positions`=[] (count 0) MATCHES portfolio.md FLAT (live table 0 data rows; closed VRT row is inside an HTML comment, −8% hard stop 2026-11-02); `/v2/orders?status=open`=[] (no orphan stops); account ACTIVE, trading_blocked=false, account_blocked=false, equity/cash $94,946.98 (100%), buying_power $379,787.92, balance_asof 2026-12-07.
- Gate 3 (universe freshness): universe.md expires 2026-12-13 ≥ today → **FRESH** (276 rows, screened 2026-12-06). No re-screen.

**Overlays / regime:**
- **PEAD posture: ELEVATED_BAR + FRESH** (pead_health.md computed 2026-12-06, expires 2026-12-13; realized_health_60d_pct **−2.605%**, health_sample_n **210**, health_ok=false) → raise EPS-surprise threshold to **>20% for ALL sectors** + cap **max new positions at 2** for this session.
- **Regime: BEAR** (live recompute: SPY 2026-12-07 close $721.09 < 200-day MA $734.79 = −1.86%, IEX n=200; pead_health snapshot spy_close 728.08 < 200MA 732.42 agrees). Bear-regime rule independently imposes >20% all sectors + max 2/week. Stricter cap = **2**. Neither leg halts.
- Macro-deferral rule: MOOT (no buys).
- DRY_RUN: **false** (strategy.md) — but this routine never trades regardless.
- Weekly new positions: **0/2** (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02; no fills since).

**Candidates researched & DROPPED (none reached a–i scoring ≥6; per MUST-NOT, cannot score ≥6 without full a–i or with a step-h regulatory flag):**
1. **MRVL** (IT/semi, ONLY active watchlist name) — Q3 FY27 (reported 2026-12-01 AMC, in-window) non-GAAP EPS $1.11 vs ~$1.10 = **+0.9% ≪ >20%**; rev $3.155B +52% YoY in-line; Q4 guide raised but **negative reaction −3.5%** (sell-the-news on Google-AI-deal timing + custom-ASIC DC concerns) → EPS-exempt guide-raise path fails on negative drift; + Lumentum $115B dilution overhang + semi→BIS. **DROP.**
2. **KLAC** (IT/semi, universe) — Q1 FY27 reported **2026-10-28 = 41 days ago → OUTSIDE 30-day signal window**; today's ~+3% premarket is sector/AI-WFE-forecast sentiment (next report ~late-Jan-2027), not a fresh earnings catalyst; the Oct print only "matched the whisper" (not a >20% surprise), stock ~−30% from high. **DROP (stale).**
3. **DELL** (IT, universe) — Q3 FY27 (Nov-24) non-GAAP EPS +40–43%, rev $54.9B +103% YoY, guide raised — but **step-h.ii EXPORT-CONTROL mandatory drop** (BIS interim final rule "Addressing Remote Access to Advanced Semiconductors," issued 2026-11-16, within 30d, hits AI-server export thesis) + DRAM/NAND margin-break (MS double-downgrade→Underweight) + −9.3% sell-the-news gap. **DROP (regulatory flag).**
4. **CRM** (IT, universe) — Q3 FY27 (Dec-2) adj EPS $4.14 vs $3.45 = **exactly +20.0% (not strictly >20%)** + **−10/−11% sell-the-news** on weak Q4 guide. **DROP.**
5. **REGN** (HC, universe) — Q3 reported 2026-10-30 = **39d → outside 30-day window**; extended near ATH on weak-signal-health tape; market_open chase-guard rejected 12+ prior sessions. **DROP (stale).**
6. **NVDA** (IT, universe) — negative catalyst: delayed 10-Q filing + disclosed material weakness in financial-reporting controls, stock −16% over 4 sessions. **DROP.**
7. **MU** (IT, universe) — Bernstein downgrade overnight (negative). **DROP.**
8. **ORCL** (IT, universe) — reports ~Dec-9/Dec-14; has NOT reported → no post-earnings signal; pre-earnings event risk (within 3 days if Dec-9). **Ineligible.**
9. **AVGO** (IT, universe) — reports **Dec-9 AMC → inside 3-day earnings window (step 4)**. **Ineligible.**
- Prior sub-bar / negative-reaction batch (VEEV +2.6%, KR +6%, HPE ~+11%, TGT +3.4%, DE Q4 miss, CPRT miss, CEG neg-drift, APP/IDXX/ROST/KEYS/A/WMT/PANW) do not re-qualify.

**Field read (FactSet, Dec-4):** Q3 aggregate EPS surprise ~2.7% (weakest in 4+ years); beats not drifting (avg beat stock +0.8% around report) — consistent with the ELEVATED_BAR weak-realized-PEAD signal. Clean >20% + positive-reaction + clean-regulatory in-universe setups essentially absent this week.

**Regulatory flags (step h):** DELL — BIS "Remote Access to Advanced Semiconductors" export-control rule (drop reason). No regulatory flag on any plannable/scored name.

**Watchlist flags (step 2 — compelling non-universe/non-active catalysts ADDED to watchlist.md as `pending_review` + Discord flag; NOT tradeable until human sets `active`):**
- **S** (SentinelOne, IT/cybersecurity) — Q3 FY27 (reported 2026-12-03) adj EPS **$0.11 vs $0.09 = +22% surprise**, rev **$314.7M +22% YoY** (beat ~$310.2M), **RAISED FY27 rev guide to ~$1.209B**, new **$300M buyback**; stock **~+10–14% positive reaction** (~+9.9% premarket Dec-4). Clean beat-and-raise clearing even the >20% ELEVATED_BAR bar. Absent from universe cache AND watchlist. Software (BIS N/A). Human-only to set `active`.
- **FIVE** (Five Below, Consumer Discretionary) — Q3 FY26 (reported 2026-12-02) EPS **$1.55 vs $1.18 = +31% surprise**, **3rd consecutive guidance raise** (FY sales $5.76–5.80B, comps 12.6–13.3%, adj EPS $10.57–10.81), comps **+15.9%**; stock **+6.8% (Dec-3)**. S&P 500 member absent from cache → likely screen-source gap. **⚠ Caveat: Q4 comp guide implies a sharp slowdown; freight costs limiting margin benefit.** Human-only to set `active`.

**Sanity-check (step 6):** 0 buys → all caps trivially satisfied (cash 100% ≥ 10% floor; concurrent 0/8 ≤ 8; new 0/2 ≤ 2 under ELEVATED_BAR/BEAR cap; no sector exceeds 30%). `market_open` MUST NOT open any position absent from this plan. Defensive all-cash posture held since VRT −8% stop exit 2026-11-02 (now ~8th consecutive 0-buy pre_market under the ELEVATED_BAR/weak-PEAD regime).

**Carry-forward flags (human action needed):**
- ⚠ **portfolio.md bloat (~540KB accumulated audit comments, exceeds single-read limit)** — recurring human-trim flag (NOT auto-trimmed; deleting audit history needs human sign-off).
- ⚠ trade_log.md VRT buy+sell rows still carry commit_sha `<pending>` (human backfill).
- ⚠ Doc discrepancy: pre_market.md/market_open.md "(currently 11%)" vs strategy.md `Max position size at entry` = 20% — strategy.md wins per CLAUDE.md; moot (0 buys). Flagged for human.
- ⚠ Recurring market_close early-fire schedule pattern — schedule-timing flag for human.
