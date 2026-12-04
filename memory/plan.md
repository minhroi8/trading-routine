# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-04 (Friday) — pre_market ~07:15 ET. Book FLAT (0/8, 100% cash), equity $94,946.98.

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

**0 planned buys / 0 planned sells / 0 trailing conversions.** No universe or active-watchlist name produced a positive fundamentals signal in the last 30 days that clears today's raised entry bar with a positive reaction. Book stays FLAT. market_open MUST NOT open any position absent from this plan.

**Gates (all passed to reach research):**
- `/v2/clock`: is_open=false (pre-mkt), next_open 2026-12-04T09:30 ET → opens TODAY, not a holiday → proceed.
- **RECONCILIATION 0/0 PASS:** Alpaca `/v2/positions`=[] MATCHES portfolio.md FLAT (live table has 0 data rows; the VRT row is inside an HTML comment, closed −8% hard stop 2026-11-02); `/v2/orders?status=open`=[] (no orphan stops); account ACTIVE, trading_blocked=false, account_blocked=false, equity/cash $94,946.98 (100%), buying_power $379,787.92.
- **Universe cache FRESH:** 308 tickers, screened 2026-11-29, expires 2026-12-06 → consumed read-only, NO re-screen.

**Overlay / regime (this session):**
- **PEAD posture ELEVATED_BAR + FRESH** (pead_health.md computed 2026-11-29, expires 2026-12-06; `realized_health_60d_pct` **−3.234%**, `health_sample_n` **180**, health_ok=false) → **EPS-surprise bar raised to >20% for ALL sectors + max 2 new positions** for the session. Overlay governs NEW entries only, never exits; may only tighten.
- **SPY 200-MA regime BULL (live):** SPY 2026-12-03 close **$739.03 > 200-day MA $734.42 = +4.61** (Alpaca IEX, n=200). Bear-regime leg INACTIVE → this is the **"bull-and-weak" case** (§1c): ELEVATED_BAR still binds the >20%-all-sectors bar + max-2 cap even on a bull tape. (pead_health.md `spy_above_200ma=false` is the stale Nov-29 snapshot $728.32 < $730.98; SPY recovered on the late-Nov relief rally, flipped bull ~Dec-1.)
- **Macro-deferral rule MOOT:** >20% EPS already enforced by ELEVATED_BAR (no Dec-4 futures/10yr data needed to tighten further).
- Weekly new positions: **0/2** (last actual fill VRT 2026-10-29, −8% hard-stop exit 2026-11-02; no fills since).

**Screening — DROPS (none reached a–i scoring ≥6; none cleared >20% EPS + positive reaction):**
- **VEEV** (universe, Health Care IT) — Q3 FY2027 (reported 2026-12-03 AMC): adj EPS **$2.40 vs ~$2.34 cons ≈ +2.6% surprise**, rev $953.4M +18% YoY, FY27 rev guide raised to $3.714–3.717B. **DROP:** EPS +2.6% ≪ >20% bar AND negative reaction (shares ~−8.6% after-hours on soft Q4 revenue-midpoint guide / R&D+Quality subscription growth stepping down to ~16%; the beat was already priced after a ~+50% six-month run).
- **KR** (universe, Consumer Staples) — Q3 FY2026 (reported 2026-12-03 BMO): adj EPS **$1.23 vs ~$1.16 cons ≈ +6% surprise** (+17% YoY), rev $34.87B +3.0% YoY (beat ~$285.9M); raised FY adj-EPS guide to $5.20–5.35 + new $2B buyback. **DROP:** EPS +6% ≪ >20% bar (ID sales ex-fuel +0.1% flat; pharmacy headwinds).
- **CRM** (universe, IT) — Q3 FY27 (Dec-2 AMC) adj EPS ~$4.14 ≈ +20.0% (AT bar, partly strategic-investment-gain inflated) but **−10/−11% sell-the-news** on weak Q4 guide (Q4 adj EPS $3.39–3.41 vs $3.54 est), PT cuts → fails step-f drift. **DROP.**
- **CPRT** (universe, Industrials) — fiscal Q1 2027 EPS **MISS** (~$0.35 vs ~$0.38). **DROP** (no surprise; Industrials also needs >20% + streak≥2).
- **MRVL** (ONLY active watchlist name, IT/semi) — Q3 FY27 (Dec-1 AMC) non-GAAP EPS $1.11 vs ~$1.10 = **+0.9%** ≪ >20%; Q4 guide raised but shares **−3.5% Dec-2** (sell-the-news on Google-AI-deal timing + custom-ASIC DC concerns); + Lumentum $115B all-stock dilution overhang + semi→BIS (Nov-16 Remote-Access rule). EPS-exempt guide-raise path fails on negative reaction. **DROP.**
- **REGN** (universe, Health Care) — Q3 reported 2026-10-30 = **35 days ago → OUTSIDE the 30-day signal window → DROP stale.** Only within-30d signal is the cemdisiran/Livsayis FDA approval (Nov-18, 16d, fully priced); extended at/near its ATH (~$978–992) on a weak-signal-health tape; chase-guard rejected 12+ consecutive prior sessions.
- **DELL** (universe, IT) — Q3 FY27 +41–44% EPS but **DROP: BIS export-control flag** (Nov-16 "Remote Access to Advanced Semiconductors" interim rule) + DRAM/NAND margin-compression thesis break + sell-the-news gap (−9.3%).
- Prior-batch sub-bar / negative-reaction names (NVDA +8%, PANW +8.2%, CEG +30% but −8.9% drift, A/IDXX/ROST/KEYS/HPE/WMT/TGT) do not re-qualify.

**Non-universe observed, NOT added (log only):** **ULTA** (Ulta Beauty, Consumer Discretionary — reported 2026-12-03 AMC per earnings calendar) is NOT in the universe cache and NOT on the watchlist; could not verify the FY2026 Q3 print (web search returned only the FY2025 Dec-2025 report) → no verified clean >20% EPS catalyst → NOT added to watchlist (consistent with sibling-restraint; pending_review backlog already ~28 unadjudicated). Other Dec-3 BMO reporters (Hormel/HRL, Dollar General/DG, Brown-Forman) are non-universe and showed no compelling >20% catalyst.

**Sanity-check:** 0 buys → all strategy.md caps trivially satisfied (cash 100% ≥ 10% floor ✓; concurrent 0/8 ≤ 8 ✓; new-this-week 0/2 ≤ 2 under ELEVATED_BAR ✓; sector 0% all ≤ 30% ✓).

**Regulatory flags:** NONE on a scored/planned name (DELL BIS, MRVL BIS noted as drop reasons only).
**Watchlist flags:** NONE (no new pending_review adds this session).
**Sizing reference (moot — 0 buys):** per-position target = 20% of equity = $94,946.98 × 0.20 = $18,989.40; the routine's "(currently 11%)" parenthetical is stale — strategy.md's 20% `Max position size at entry` field wins per CLAUDE.md.

**Carry-forward (human):** portfolio.md ~524KB bloat (embedded last_reconciled audit history exceeds single-read limit — needs human trim/rotate, sign-off required); trade_log.md VRT buy+sell rows still carry `commit_sha <pending>` (human backfill); pre_market.md/market_open.md "(currently 11%)" vs strategy.md 20% doc discrepancy (strategy.md wins; moot today); recurring market_close early-fire schedule flag. Log rotation of now-aged research_log rows (2026-11-19, ~15d > 14-day window) DEFERRED to market_close (pre_market appends only).

DRY_RUN: false.
