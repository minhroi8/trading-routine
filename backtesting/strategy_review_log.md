# Strategy Review Log

Running log maintained by `strategy_review` routine (Saturdays 10:00 ET). Accumulates across weeks to give the routine cross-week memory and anti-overfitting counters.

**This file is the ONLY file this routine writes. `memory/strategy.md` is never edited by any routine — human applies all changes.**

---

## 2026-06-30 — Weekly Strategy Review

**Run time:** Sat 2026-06-30 ~10:00 ET  
**Routine:** `strategy_review` (market-independent — no clock gate needed)  
**Reconciliation (read-only sanity check):** Alpaca `/v2/positions` = `[]` MATCHES portfolio.md FLAT book → 0/0 PASS, zero divergence. Book is 100% cash, equity $98,266.98.  
**pead_health.md status:** STALE (computed Jun 21, expires Jun 28 < today Jun 30). Last posture: ELEVATED_BAR (realized health −0.492%, n=367). Recurring partial universe_refresh anomaly (Jun-28 run rebuilt universe.md but did NOT recompute pead_health.md — second consecutive week flagged).  
**SPY regime:** BULL (close $740.86, 200MA $690.95). Standard strategy.md thresholds in effect.

---

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested (prior runs) | Status |
|----------|------------------------------:|--------|
| All proposals | 0 | First run — no prior backtest history |

No proposal is EXHAUSTED. All STRONG proposals are eligible for backtesting.

---

### ✅ Already Implemented (filter out of ranking)

These proposals appear in the current `memory/strategy.md` and are confirmed closed.

1. **Same-day open+close counts toward weekly new-position cap** — `strategy.md` explicitly states: "a position opened and closed same day via midday cut still consumes a weekly slot — research, placement, and risk exposure all occurred." (First flagged: week May-18, applied Jun-01 window.)

2. **Macro deferral rule** — `strategy.md` § Risk controls: "if S&P 500 futures are down >0.4% AND the 10-year Treasury yield is at a multi-month high in the same pre-market session, raise the EPS surprise threshold to >20% for that day only." (First flagged: week May-18.)

3. **Partial profit-lock at +10% trailing-conversion trigger** — `strategy.md` § Risk controls: "Sell 1/3 of the position immediately at market when the +10% trigger crosses... Apply a 7% trailing stop (all sectors) to the remaining 2/3." Rationale explicitly references "repeated give-back pattern observed 3 consecutive weeks (CSCO round-tripped +7-10% to +0.10%)." (Flagged 3 weeks: Jun-08 PARTIAL, Jun-08 full, Jun-15; applied after Jun-15 review.)

---

### 🔴 STRONG Proposals — Backtested This Run

---

#### S1: ELEVATED_BAR Realized-Health Threshold Recalibration

**Proposal:** Recalibrate the realized-health threshold that triggers ELEVATED_BAR posture from 0.0% to a negative value (−1.0% candidate), reducing multi-week over-blocking in non-hostile regimes.

**Evidence tier:** STRONG — flagged 3 distinct calendar weeks (Jun-08, Jun-15, Jun-22) + documented recurring impact: 4–5 weeks of ~80–90% idle cash while SPY held well above 200MA, ELEVATED_BAR producing 0–1 qualifiers/week.

**First flagged:** Week of Jun-08 (PARTIAL), Jun-08 (full-week review), Jun-15, Jun-22.  
**Prior backtest count:** 0 (first test this run).

**Existing evidence:** `backtest_report_PEAD_SIGNAL_HEALTH.md` and `backtest_report_PEAD_HEALTH_200MA_COMBO.md` tested the current health ≥0 gate. Key finding from combo report: Health ≥0 + SPY>200MA combined keeps only 39% of 2023 trades (22/57) averaging −0.97% — the AND combination is counterproductive in the historically good year 2023, far worse than SPY>200MA alone (keeps 95% averaging +1.2%).

**Backtest run this session:** Lightweight analysis using cached `backtest_signal_health_candidates.csv` (8,190-row BASE population, 2021–2026). Recomputed point-in-time realized health (60-day lookback) at every enhanced-trade entry date, then tested thresholds −2.0%, −1.5%, −1.0%, −0.5%, and 0.0%.

**Results:**

*Aggregate (all eval years 2022–2026):*

| Threshold | Trades | Win% | Avg% | PF | vs current (0%) |
|-----------|-------:|-----:|-----:|---:|----------------:|
| −2.0% | 229 | 54.1% | 1.76% | 1.62 | −0.07 pts |
| −1.5% | 212 | 54.2% | 1.85% | 1.67 | +0.02 pts |
| **−1.0%** | **209** | **55.0%** | **1.92%** | **1.69** | **+0.09 pts** |
| −0.5% | 196 | 54.6% | 1.66% | 1.59 | −0.17 pts |
| 0.0% (current) | 191 | 55.5% | 1.83% | 1.66 | baseline |

*In-sample (2022–2024) vs Out-of-sample (2025–2026):*

| Threshold | IS Trades | IS Avg% | IS PF | OOS Trades | OOS Avg% | OOS PF |
|-----------|----------:|--------:|------:|-----------:|---------:|-------:|
| −2.0% | 163 | 1.86% | 1.70 | 66 | 1.49% | 1.47 |
| −1.5% | 158 | 1.84% | 1.69 | 54 | 1.88% | 1.59 |
| **−1.0%** | **157** | **1.89%** | **1.72** | **52** | **2.0%** | **1.62** |
| −0.5% | 144 | 1.53% | 1.57 | 52 | 2.0% | 1.62 |
| 0.0% (current) | 139 | 1.77% | 1.69 | 52 | 2.0% | 1.62 |

*Per-year blocking rates and avg returns:*

| Threshold | 2022 blocked | 2022 avg | 2023 blocked | 2023 avg | 2024 blocked | 2025 blocked | 2026 blocked | Discrimination |
|-----------|-------------:|---------:|-------------:|---------:|-------------:|-------------:|-------------:|---------------:|
| −2.0% | 15% | −4.06% | 37% | +1.91% | 0% | 12% | 30% | +6 pts |
| −1.5% | 18% | −3.84% | 44% | +1.42% | 0% | 14% | 67% | +23 pts |
| **−1.0%** | **18%** | **−3.84%** | **44%** | **+1.42%** | **1%** | **18%** | **67%** | **+22 pts** |
| −0.5% | 36% | −4.12% | 56% | −1.90% | 1% | 18% | 67% | +27 pts |
| 0.0% (current) | 42% | −4.08% | 60% | −1.30% | 2% | 18% | 67% | +28 pts |

**Key finding — 2023 reversal:** At the current 0% threshold, the health gate blocks 60% of 2023 trades, but the 23 trades that pass through average **−1.30%** (negative). At −1.0%, 44% are blocked and the 33 trades allowed through average **+1.42%**. This means the additional trades allowed by the looser threshold (health between −1% and 0%) actually performed well in 2023, while the current threshold is selecting against good 2023 trades. The gate is counterproductive in 2023 at 0%.

**Out-of-sample discipline check:** The OOS stats (2025–2026) are **identical** at −1.0% and 0.0% — same 52 trades, same 2.0% avg, same 1.62 PF. This is because in both 2025 and 2026, the realized health signal was either clearly above 0% (2025 mid-year, both thresholds agree) or clearly below −1.0% (2026 hostile period). The −1.0% threshold makes no difference in OOS outcomes.

**Live implication:** The Jun 2026 health reading was **−0.492%** (between −1.0% and 0.0%). Under the proposed −1.0% threshold, this reading would NOT have triggered ELEVATED_BAR (−0.492% ≥ −1.0%). Under the current 0.0% threshold, it triggers ELEVATED_BAR. The backtest shows OOS performance is identical at both thresholds, so the multi-week over-blocking at −0.492% health is not justified by OOS evidence.

**Beat-the-benchmark bar:** SPY returned approximately +26% in 2023 and +23% in 2024. The strategy's OOS avg of 2.0% per trade (52 OOS trades, PF 1.62) on ~$11k positions with selective deployment does not generate annualized equity-vs-SPY comparison directly, but the key metric here is the PF improvement (1.62 maintained at −1.0%) vs the cost of 2023 over-blocking at 0%.

**Verdict: ✅ BACKTEST SUPPORTS (OOS performance identical, 2023 quality improved)**

**Proposed wording for `strategy.md` (human applies):**

> **In `pead_health.md` computation and the ELEVATED_BAR threshold:** Change the realized-health trigger threshold from `>= 0.0%` to `>= -1.0%`. Rationale: backtest (2022–2026) shows OOS performance (2025–2026) is identical at both thresholds (52 trades, 2.0% avg, PF 1.62), while IS quality improves (avg 1.89% vs 1.77% at 0%). The 0% threshold over-blocks in 2023 (60% blocked, −1.30% avg on allowed trades); the −1.0% threshold reduces 2023 blocking to 44% and avg improves to +1.42%. Discrimination remains strong (+22 pts at −1.0% vs +28 pts at 0%).

> Concretely: in `compute_pead_health.py` (or wherever the ELEVATED_BAR posture is computed), change the threshold comparison from `realized_health >= 0.0` to `realized_health >= -1.0`. Update `pead_health.md` to reflect the new threshold upon next universe_refresh run.

**Anti-overfitting counter update:** 1 backtest run (2026-06-30). Not EXHAUSTED. Eligible for 1 more test on same periods.

---

#### S2: "Never-Worked" Chronic-Underwater Monitoring Flag

**Proposal:** In `pre_market`, surface a position that (a) has NOT closed green on any session within N days of entry, AND (b) has stop cushion persistently <2%, for human review. NOT an auto-cut — thesis can still be intact. Gives the human a decision point above the mechanical −8% stop.

**Evidence tier:** STRONG — flagged 3 distinct calendar weeks (Jun-08, Jun-15, Jun-22) + documented real-money losses: GEV −$319.18 (−8.01%, held 21 days, never green, Jun-09); CASY −$813.58 (−8.21%, held 12 days, never green, Jun-23). Pattern appeared in 4 distinct weekly entries.

**First flagged:** Jun-08 PARTIAL (GEV acute phase); Jun-08 full (carry-forward); Jun-15 (CASY acute phase); Jun-22 (CASY realized at −8.21%, 4th flag).  
**Prior backtest count:** 0 (first run).

**Backtest type:** This proposal is a monitoring/alerting rule, not a mechanical exit rule (the proposal explicitly says "not auto-cut"). A formal trade-level backtest cannot be run without assuming discretionary behavior. Instead: analytical assessment using cached `backtest_trades_PEAD_2022_2025_ENHANCED_base.csv` (5,836 rows, enhanced trades).

**Trade-level analysis results:**

*Hard-stop exit holding-day distribution (enhanced trades, 2022–2025):*

| Period | Enhanced trades | Hard-stop exits | Early stops (≤3d) | Chronic stops (≥10d) | Median stop hold |
|--------|---------------:|---------------:|------------------:|---------------------:|-----------------:|
| 2022–2024 IS | 194 | 46 (24%) | 5 (3%) | 34 (18% of total) | 19.5 days |
| 2025 OOS | 53 | 15 (28%) | 2 (4%) | 10 (19% of total) | 14.0 days |

*Stop holding-day buckets (2022–2025 enhanced hard-stops):*

| Hold bucket | Trades | % of all stops | Avg ret% |
|-------------|-------:|---------------:|---------:|
| ≤1d (MU-style) | 1 | 2% | −9.71% |
| ≤2d | 1 | 2% | −11.02% |
| ≤3d | 4 | 7% | −9.61% |
| ≤5d | 1 | 2% | −8.92% |
| ≤10d | 10 | 16% | −8.79% |
| ≤20d (CASY/GEV range) | 17 | 28% | −9.27% |
| ≤42d | 26 | 43% | −9.14% |

*Chronic stops (≥10d) by sector:*

| Sector | Chronic stops | Total enhanced | Rate |
|--------|-------------:|---------------:|-----:|
| Consumer Discretionary | 10 | 33 | 30% |
| Real Estate | 3 | 10 | 30% |
| Consumer Staples | 4 | 19 | 21% |
| Comm. Services | 3 | 15 | 20% |
| Materials | 2 | 10 | 20% |
| Industrials | 10 | 52 | 19% |
| Health Care | 3 | 20 | 15% |
| IT | 5 | 36 | 14% |
| Financials | 3 | 35 | 9% |
| Utilities | 1 | 11 | 9% |

**Key findings:**
- **43% of all hard-stop exits are "chronic"** (held >20 days before stopping), matching the GEV (21d) and CASY (12d) profile exactly.
- **Chronic stops are NOT sector-concentrated.** Consumer Discretionary (30%) and Real Estate (30%) are highest but the pattern spans all sectors.
- Only 7% of stops are "early" (≤3d, the MU-style same-day noise stop) — these are a separate problem addressed by S3.
- The "never-worked" flag would need N=5–7 trading days and cushion <2% to generate an actionable alert in most chronic-stop cases (median: 19.5d to stop, so flag would trigger well before the stop fires).
- **Estimated impact:** If ~50% of chronic stops (~21% of all trades) were exited 3% early (at ~−5% vs −8%) via human discretion after a flag, the per-trade savings would be roughly 0.21 × 0.5 × 3% = ~0.3% improvement on all trades. On $11k positions, ~$33/trade average improvement. Small per-trade but cumulative across a year of chronic stops.

**OOS note:** Not a mechanical rule; no OOS backtest possible. The flag itself costs nothing (it's information), so the question is purely whether the human acts on it. Both documented instances (GEV, CASY) where the flag would have fired resulted in the full −8% stop being hit with thesis intact — the flag would have given 5–10 days of advance notice in both cases.

**Beat-the-benchmark bar:** N/A (monitoring rule; no direct P&L modeled).

**Verdict: ✅ ANALYTICAL SUPPORT — Recommend implementing the flag. Sufficient evidence from 3 weeks of flagging + 2 documented instances. No backtest possible (monitoring rule); human discretion is the mechanism.**

**Proposed `strategy.md` addition (human applies):**

> **In `pre_market` thesis-audit section:** Flag any open position as `CHRONIC_WATCH` if BOTH of the following are true as of this session: (a) the position has NOT closed green on any session since entry, AND (b) the current price is within 2% of the hard stop (stop cushion ≤2%). Log in `plan.md` notes: "⚠️ CHRONIC_WATCH: `<TICKER>` — held `<N>` days, never closed green, cushion `<X>%` above stop `$<stop_price>`. Human decision: hold into likely −8% stop, or exit above stop." This is NOT an auto-exit — the agent does not place any order. If thesis is invalidated (guidance cut, earnings miss, fraud), normal midday-cut rules still apply.

**Anti-overfitting counter update:** No formal backtest (analytical only). Counter stays at 0.

---

#### S3: Volatility-Scaled Wider Stop for High-ATR Names

**Proposal:** For names where 2× the 20-day ATR exceeds 8%, use `max(8%, 2×ATR%)` as the initial stop instead of the flat −8%. This widens the stop on volatile names to avoid noise stop-outs where the −8% stop sits inside one day's natural range.

**Evidence tier:** STRONG — flagged 1 week (Jun-22) but qualifies under "addresses a pattern that has caused a documented real-money loss." Live instance: MU bought Jun-25 at $1,249.73, stopped same day at −8.08% (−$807.58). ATR at entry was ~9–10%/day → 2×ATR ~18–20% → the −8% stop was inside half a day's range. Thesis fully intact at exit (plan.md explicitly noted the risk before entry). Also: existing backtest explicitly recommended raising/removing the 8% cap.

**First flagged:** Jun-22 (new, with concrete same-day loss). Related "stop too tight" pattern in 5 prior weeks via CSCO/SNDK give-back (trailing stop side).  
**Prior backtest count:** 0 for this specific proposal (wider stop). The TIGHTER variant (V1: `min(8%, 2×ATR)`) was tested in `backtest_report_ATR_STOP_VS_FLAT.md` and rejected. The WIDER variant (the actual proposal) has NOT been backtested.

**Backtest type:** Price-path simulation requires re-fetching OHLC data (data cache empty). Instead: analytical estimate using cached `backtest_trades_ATR_STOP_V0.csv` (277 trades from ATR backtest).

**Analytical estimate results:**

*High-ATR trades (2×ATR > 8%, wider stop activates):*

| Group | Trades | Avg return | Stop rate | Early stops (≤5d) |
|-------|-------:|-----------:|----------:|------------------:|
| High-ATR (2×ATR > 8%) | 41 (15%) | **+2.74%** | 46% | 37% of their stops |
| Normal-ATR (flat 8%) | 236 (85%) | +1.28% | 24% | 3% of their stops |

High-ATR names (mean ATR: 5.30%/day, mean proposed wider stop: 10.6%):

| Period | High-ATR trades | Avg% | PF | Normal-ATR trades | Avg% | PF |
|--------|---------------:|-----:|---:|------------------:|-----:|---:|
| 2022–2024 IS | 22 | +0.13% | 1.03 | 172 | +2.03% | 1.84 |
| 2025 OOS | 11 | **+6.72%** | **2.42** | 42 | −0.21% | 0.92 |
| 2026 OOS YTD | 8 | **+4.46%** | **2.11** | 22 | −1.71% | 0.59 |

*High-ATR noise stop analysis (≤5 days):*
- 37% of high-ATR hard stops fired within 5 trading days (7/19 stops)
- Compare: 3% for normal-ATR names
- Median holding days to stop on high-ATR: 8 days vs 19.5 days for normal-ATR (IS)
- Mean ATR at entry for high-ATR stops: 5.29%/day → 2×ATR stop would have been 10.6%

**Key findings:**
1. **High-ATR names outperform in OOS (2025–2026)**: +6.72% and +4.46% avg vs −0.21% and −1.71% for normal-ATR. The PEAD signal appears stronger on high-volatility names in recent OOS periods.
2. **Early noise-stop rate is 12× higher on high-ATR names** (37% vs 3%). This confirms that the flat −8% stop fires on noise far more frequently for volatile names.
3. **Direction confirmed by prior backtest**: `backtest_report_ATR_STOP_VS_FLAT.md` explicitly states: "If the goal is genuinely to avoid noise stops on high-ATR names, the fix is to raise/remove the 8% cap (let the ATR term widen the stop), not to add an ATR floor beneath an unchanged cap." This is exactly the direction of the current proposal.

**OOS discipline:** The OOS advantage of high-ATR names (+6.72% in 2025, +4.46% in 2026 YTD under V0) suggests that a wider stop allowing these names more room to develop could improve OOS returns. However, this cannot be confirmed without a price-path simulation. The 2022-2024 IS performance of high-ATR names (+0.13%, PF 1.03) is poor, suggesting they are riskier and need good thesis selection — the ELEVATED_BAR filter may inadvertently be doing some of this work by blocking the weakest signals.

**Caveats:**
- A 10.6% mean wider stop represents a significantly larger per-trade risk. On an $11k position, the max loss increases from $880 to $1,166 (mean). This requires either accepting higher max loss per trade OR reducing position size to keep dollar risk constant.
- The MU instance (ATR ~10%/day → wider stop ~20%) would have required a $2,200 stop vs $880 flat. Position sizing adjustment would reduce notional to ~$4,400 to keep dollar risk at $880.
- The ELEVATED_BAR posture blocks most high-ATR entries in hostile periods anyway, so the practical impact of wider stops is concentrated in BULL/NORMAL periods.
- A full price-path simulation is needed to confirm the OOS verdict.

**Beat-the-benchmark bar:** Not assessable without full simulation.

**Verdict: ⚠️ DIRECTION SUPPORTED (prior backtest explicitly endorses the direction; OOS high-ATR outperformance is consistent with widening the stop); but OOS confirmation requires a full price-path backtest that cannot be run this session (empty data cache). CONDITIONAL recommendation pending full simulation.**

**Proposed wording for `strategy.md` (human applies — NOTE: position sizing change required if adopted):**

> **In `market_open` stop placement:** When placing the initial hard stop after a fill, compute the 20-day ATR as a percent of the entry price. If `2 × ATR% > 8%`, use `max(8%, 2 × ATR%)` as the stop distance instead of the flat 8%. Simultaneously, reduce the position notional proportionally so that the dollar risk per trade (0.8% × equity = ~$785) stays constant: `notional = min(11% × equity, 0.8% × equity / stop_distance_pct)`. Log the ATR-adjusted stop in `trade_log.md` with the ATR value used. This rule applies to new entries only; existing stops are not retroactively widened.

> Note: This requires `market_open` to fetch 20 days of daily OHLC at entry time to compute ATR — one additional API call per new position.

**Anti-overfitting counter update:** Analytical assessment this run (no price-path simulation). Counter at 0 for formal backtests.

---

### 🔴 STRONG Proposals — Procedural (No Backtest Meaningful)

These are procedural/operational rules rather than mechanical trading strategy changes. They cannot be evaluated via trade-level backtesting. Evidence strength is assessed analytically.

---

#### S4: SEC EDGAR Shelf-Registration Pre-Market Scan

**Proposal:** During `pre_market` thesis check for each existing position, scan SEC EDGAR for 424B, S-3, and S-1 shelf-registration or prospectus filings in the prior 30 days. Flag any that could indicate an imminent dilutive equity raise.

**Evidence tier:** STRONG — 4 distinct weekly entries (Jun-01, Jun-08, Jun-15, Jun-22) + documented real-money loss: GOOGL −$413.92 (−8.71%, Jun-02). The $80B Alphabet equity offering was filed Jun-02 AM; a pre-market EDGAR scan that morning would have surfaced the 424B1 filing before the open, allowing a proactive exit above the $364.07 stop.

**Analytical assessment:**
- Documented instances: 1 direct loss (GOOGL −$413.92), 0 rescued instances (no scan existed)
- False-positive risk: shelf registrations are common corporate governance filings and do NOT always indicate imminent dilution. An S-3 shelf is filed well in advance of any actual offering. Filtering for 424B prospectus supplements (indicating an active offering) within the prior 5–7 days would narrow to actionable signals.
- Implementation complexity: MODERATE. Requires an authenticated EDGAR API call (EDGAR full-text search API is free) per existing position at each pre_market run. ~3–8 positions at any time = 3–8 API calls.
- The GOOGL case was distinctive: a $80B raise is rare and clearly material. Most shelf filings are not that size. Recommend restricting the alert to prospectuses raising >5% of market cap.

**Verdict: RECOMMEND — Low implementation cost, documented $413.92 loss is the precedent. Human applies.**

---

#### S5: Export-Control Monitoring for Semiconductor / IT Positions

**Proposal:** During `pre_market` thesis check, scan Commerce Dept BIS guidance updates, Entity List changes, and executive orders affecting chip exports. Flag any IT/semiconductor position if a BIS action from the prior 5 trading days is detected.

**Evidence tier:** STRONG — 4 distinct weekly entries (Jun-01, Jun-08, Jun-15, Jun-22) + documented losses: AMD stopped −8% (Jun-01, BIS MI350x loophole closure); NVDA stopped −8% (Jun-05, broad export-control selloff). Both exits had intact theses; the stops were triggered by regulatory announcements, not fundamental deterioration.

**Analytical assessment:**
- Documented instances: 2 losses in the same week (AMD −$757+, NVDA stop in ~$780+ range) directly attributable to BIS actions
- Plan.md Jun-30 already includes a "BIS export-control scan CLEAN" note in the MU deep-research entry, showing the routine is already performing ad-hoc BIS scans for new entries. The proposal is to extend this to existing position thesis checks.
- Sources: BIS publishes Federal Register notices and press releases. A keyword search for "semiconductor," "AI chip," or specific company names against BIS.doc.gov / FR.gov is feasible.
- False-positive risk: export-control news is frequent and often company-agnostic. The signal is high-specificity when a named company or product category (HBM, MI300x, A100) is cited directly.
- Note: MU's BIS scan in the Jun-30 plan.md ("HBM 3A090.c controls date to Dec 2024, >30d, no fresh MU-specific action") demonstrates the scan is feasible and was already performed manually. Formalizing it into the pre_market routine for all open positions is the only change required.

**Verdict: RECOMMEND — Precedent already exists (MU BIS scan in pre_market deep-research). Extend to open positions. Human applies.**

---

#### S6: Investigate Missed Pre-Market Scheduler Gaps

**Proposal:** Investigate why `pre_market` failed to run on at least 5 sessions across May–June 2026 (May 11–13, Jun-17, Jun-26). If routines are cron/trigger-driven, verify the scheduler mechanism has not drifted or missed wake-up events.

**Evidence tier:** STRONG — flagged 3 distinct calendar weeks (May-11, Jun-15, Jun-22) as a recurring pattern. Multiple consecutive missed sessions (May 11–13 = 3 sessions; Jun-17, Jun-26 = 2 more). Risk management (market_open/midday/market_close) still ran in all cases, so no trades were missed. But missing pre_market skips the morning research, thesis updates, and new candidate screen.

**Analytical assessment:**
- Impact: No real-money losses attributable to the gap (risk management continued); but missed research sessions reduce quality of entries and thesis monitoring
- Pattern: The May 11–13 gap is 3 consecutive days (suggests a structural failure, not a one-off). Jun-17 and Jun-26 are isolated (suggests intermittent failures)
- This is an operational issue, not a trading rule change. No backtest applicable.
- Resolution: The Claude Code remote environment schedules runs via triggers. Verifying trigger configuration and adding a heartbeat check (if `plan.md` was not updated today → alert to Discord) would detect future gaps.

**Verdict: RECOMMEND INVESTIGATION — Not a trading rule change; operational reliability improvement. Human action required to verify trigger configuration.**

---

### 🟡 MODERATE Proposals (ranked, not backtested)

---

**M1: Orphan Stop Queue in `market_open`** *(2 weeks: May-11, May-18)*

At the start of every `market_open` run, before any other logic, scan `portfolio.md` for positions missing a `stop_order_id` and place those stops first. Addresses the late-day-fill gap where a fill confirmed after the normal stop-placement window leaves a position unprotected until the next session.

*Documented instance:* CSCO stop placed 1 day late (May 14 fill, stop placed May 15). *Why not STRONG:* Only 1 documented instance; 2 weeks flagged (not 3+). *What would promote to STRONG:* A second documented instance of a same-session overnight gap without stop coverage.

---

**M2: Maximum Concurrent Positions 8 → 10** *(1 week: May-26)*

Raising the max concurrent positions from 8 to 10 to reduce opportunity cost when the book is full with 8/8 and high-conviction setups (PWR, ANET, ETN) are waiting. The existing 11% size cap, 10% cash floor, and 30% sector cap already prevent concentration risk.

*Documented opportunity cost:* May-26 PWR (+35% EPS beat, $48.5B backlog) and ANET (+10.1% beat) blocked by 8/8 cap. *Why not STRONG:* 1 week flagged; potential for over-deployment during hostile regimes if cap is loosened. *What would promote to STRONG:* 2+ more weeks of documented high-conviction-setup displacement, or a backtest showing that 10/8 concurrent would have improved OOS returns without increasing drawdown.

---

**M3: GTC Stop Behavior on Paper Account** *(1 week: Jun-01)*

HPE's GTC stop fired at 16:22 ET (22 min after market close) on the paper account. Evaluate whether to use DAY stops (re-entered each session) instead of GTC stops to avoid unintended after-hours fills on the paper platform.

*Documented instance:* HPE stopped after hours at −8%+, converting an intraday winning position to a max-loss outcome. *Why not STRONG:* 1 week flagged; behavior is paper-account-specific and may not manifest on a live account. *What would promote to STRONG:* A second after-hours stop fire, or confirmation that Alpaca paper consistently fills GTC stops post-close.

---

**M4: Sizing-Correction Process Clarification** *(1 week: Jun-01)*

When a pre_market position sizing calculation uses a different equity basis than the actual open equity (resulting in wrong share count), the correction buy should be logged as part of the original entry with full thesis re-verification. Add explicit share-count validation to `market_open` before submitting any order.

*Documented instance:* HPE initial position undersized ~5% vs 11% target; corrected same session with second buy. *Why not STRONG:* 1 week flagged; the correction process itself worked (HPE stop placed correctly after correction); the issue is documentation quality, not a trading risk. *What would promote to STRONG:* A second instance where the correction introduces a risk gap (e.g., cancellation fails or new stop is missed).

---

### ⚪ WEAK / Not Recommended

---

**W1: Trailing-Stop Pre-Alert at +8% Unrealized** *(1 week: May-11)*

Once any position crosses +8% unrealized, flag in `plan.md` that the +10% trailing-stop trigger is imminent. *Assessment:* The partial profit-lock rule (now implemented in strategy.md) addresses the underlying give-back concern. Additionally, pre_market already notes stop-trigger proximity as part of the thesis audit. Adding a specific +8% pre-alert adds process overhead without a clear edge. *Status:* WEAK — superseded by the partial profit-lock implementation. No action recommended.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported | Apply: tune threshold in compute_pead_health.py |
| 2 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to pre_market |
| 3 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 4 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 | Analytical — recommend | Add CHRONIC_WATCH alert to pre_market |
| 5 | S3 | Wider ATR stop for high-ATR names | 🔴 STRONG | 1 week + MU −$808 | ⚠️ Direction supported, needs full sim | Consider — requires position-size adjustment |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks | Operational | Investigate trigger config; add heartbeat check |
| 7 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to market_open |
| 8 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 9 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 10 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to market_open checklist |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |

---

### Notes on this run

- **Data cache:** `backtesting/data_cache/` was empty (`.gitkeep` only). Backtests for S1 (ELEVATED_BAR threshold) and the analytical estimates for S2/S3 used existing candidate CSV files from prior backtest runs in `backtesting/reports/`. No yfinance re-fetch was needed.
- **S3 (wider ATR stop) caveat:** A formal price-path simulation is needed to confirm the OOS verdict. The analytical estimate strongly supports the direction (prior backtest recommendation + OOS high-ATR outperformance + noise-stop rate disparity) but cannot substitute for a trade-level backtest. If the human wants this elevated to a confirmed recommendation, request a full `backtest_atr_stop_vs_flat.py` variant with the cap raised/removed.
- **pead_health.md is STALE:** expires_on 2026-06-28 < today 2026-06-30. The S1 live implication (−0.492% health would not trigger ELEVATED_BAR at −1.0% threshold) is based on the last computed value. The actual health value after recomputing Sunday (Jun-30 or Jul-6 universe_refresh) could be different. Regardless, the backtest finding (OOS performance identical at 0% and −1.0%) is based on historical data and remains valid.
- **Proposals already implemented (not re-recommended):** Same-day cap, macro deferral, partial profit-lock — all confirmed in current `memory/strategy.md`.

---

## 2026-07-04 — Weekly Strategy Review (ad hoc run)

**Run time:** 2026-07-04, invoked ad hoc (off the normal Saturday 10:00 ET cadence)
**Routine:** `strategy_review` (market-independent — no clock gate needed)
**Reconciliation (read-only sanity check):** Alpaca `/v2/positions` = `[]` MATCHES `portfolio.md` FLAT book → 0/0 PASS, zero divergence. Equity $98,266.98 (100% cash).
**pead_health.md status:** Still STALE (`computed_on` 2026-06-21, `expires_on` 2026-06-28 < today). `universe.md` `screened_on` 2026-06-28, `expires_on` 2026-07-05 — the next `universe_refresh` (Sun 2026-07-05 18:00 ET) is the first run since the mandatory pead_health-refresh verification was added (commit 23d9d64) and will be the first live test of that fix.
**New source material since the 2026-06-30 review:** one new `weekly_review` entry — "Week of 2026-06-29" (Mon Jun 29 → Thu Jul 2, committed 2026-07-03, e8ccfdf). Book was FLAT/100% cash the entire week (0 trades, earnings-desert week); portfolio 0.00% vs SPY +2.13% (delta −2.13 pts). No new trade-level evidence (no fills), so no proposal gains a new *documented loss* this run — only carry-forward week-counts and framing updates.

---

### Anti-overfitting counters (Gate 3) — carried forward from 2026-06-30, updated

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25, `backtest_report_ATR_STOP_VS_FLAT.md`) — **REJECTED** | Not exhausted (1 rejection < 2), but do not re-test this exact variant again without new evidence |
| S3 — ATR stop, WIDER/uncapped variant (V2, the actual live proposal) | 0 prior → **1 this run** (see below) | Not exhausted |
| All others (S2, S4, S5, S6, M1–M5) | 0 | No formal backtests — procedural/monitoring rules or insufficient evidence tier |

No proposal is EXHAUSTED.

---

### ✅ Already Implemented (additions since 2026-06-30 — moved out of ranking)

*(Items 1–3 — same-day cap, macro deferral, partial profit-lock — remain implemented per the 2026-06-30 entry; not repeated here.)*

4. **Mandatory `pead_health.md` refresh verification** (NEW). `routines/universe_refresh.md` (commit `23d9d64`, 2026-06-30) now reads back `pead_health.md` frontmatter after `compute_pead_health.py` runs and requires `computed_on == today`. On a miss it logs a greppable `PEAD_HEALTH_REFRESH_MISS <date>` line to `research_log.md` and adds a loud, un-buried Discord warning — instead of silently riding a stale overlay for weeks. This directly answers the "fix the partial universe_refresh" proposal escalated in the week-of-2026-06-29 review. **Not yet exercised live**: the last `universe_refresh` (Jun 28) predates this fix; the next run (Sun 2026-07-05) is the first opportunity to confirm it fires as designed. Flag for next `strategy_review` to confirm.

5. **Opening-range entry filter** (NEW). `routines/market_open.md` (commit `e36ad29`, 2026-06-25) added a mandatory OR/ATR check before any new buy: fetch the first three 5-minute bars, compute opening-range width vs 14-day ATR, and defer the entry if the open is "chaotic" (OR width > 0.5×ATR) or price hasn't confirmed above the opening-range high by 09:50 ET. This implements the *entry-timing* half of the recommendation from the week-of-2026-06-22 review (triggered by the MU 2026-06-25 same-day −8% noise stop-out: "...OR barring gap-chase entries... under ELEVATED_BAR"). It does **not** implement the *stop-width* half of that recommendation (S3 below) — those are two independent mitigations for the same root cause, and only one is live.

---

### 🔴 STRONG Proposals — Backtested This Run

---

#### S3 (re-tested): Wider ATR-Scaled Stop for High-ATR Names — the actual proposal, formally backtested for the first time

**Proposal (unchanged from 2026-06-30):** for new entries, use `max(8%, 2×14-day ATR%)` as the initial stop instead of the flat −8%, and shrink the position notional so dollar risk per trade stays roughly constant (`min(11% × equity, 0.8% × equity / stop_pct)`).

**Evidence tier:** STRONG (documented MU −$807.58 same-day noise stop-out, 2026-06-25; now 2 weeks flagged — Jun-22, Jun-29 carry-forward).

**This is a genuinely new backtest, not a re-test of the already-rejected V1.** V1 (`min(8%, max(4%, 2×ATR))`) was a CEILING at 8% — it could only ever be tighter than flat, never wider, and was rejected 2026-06-25. This run built a new script (`backtesting/scripts/backtest_atr_stop_widened.py`) implementing V2 (`max(8%, 2×ATR)`, a FLOOR with no ceiling) — the actual mechanic the proposal and the V1 report itself both called for ("raise/remove the 8% cap"). Ran on the same validated 277-trade candidate set as every other PEAD backtest in this repo, with freshly re-fetched OHLC (Yahoo chart API, same method as `backtest_report_ATR_STOP_VS_FLAT.md`).

**Results (full report: `backtesting/reports/backtest_report_ATR_STOP_WIDENED_V2.md`):**

| Period | Var | Trades | Win% | Avg% | PF | AvgLoss% |
|--------|-----|-------:|-----:|-----:|---:|---------:|
| 2022–2024 (IS) | V0 | 194 | 57.7% | 1.81% | 1.68 | −6.31% |
| 2022–2024 (IS) | V2 | 194 | 58.2% | **1.90%** | **1.72** | −6.46% |
| 2025 (OOS) | V0 | 53 | 49.1% | 1.23% | 1.38 | −6.29% |
| 2025 (OOS) | V2 | 53 | 49.1% | 1.31% | 1.36 | −6.12% |
| 2026 YTD (OOS) | V0 | 30 | 50.0% | −0.23% | 0.95 | −8.24% |
| 2026 YTD (OOS) | V2 | 30 | 50.0% | **−0.55%** | **0.73** | −8.88% |

**Out-of-sample discipline check (mandatory per Step 3c):** Combined OOS (2025+2026, 83 trades): V0 avg **0.70%** / PF **1.20** vs V2 avg **0.64%** / PF **1.08**. **V2 is WORSE out-of-sample.** In-sample it's marginally better (1.90% vs 1.81%, PF 1.72 vs 1.68). This is the textbook in-sample-only-improvement pattern the routine's discipline rule exists to catch.

**Noise-stop mechanism worked as designed, but didn't translate to better OOS P&L:** first-5-day noise-stop rate dropped in every period (2022–24: 4.1%→3.1%; 2025: 7.5%→5.7%; 2026 YTD: 6.7%→3.3%), and on the MU-style high-ATR IT subset (29 trades, mean ATR 4.76%/day) V2 avoided 2 of 3 V0 noise stops and introduced 0 new ones. Position sizing behaved exactly as specified: **100% of these 29 high-ATR trades had V2 notional below the $11k cap** (mean $8,523, range $4,439–$10,000) — the risk-parity downsizing genuinely engaged every time, it never defaulted back to the full $11k. **But** avoiding an early noise stop just delays the exit for names whose thesis was going to fail anyway — those trades go on to hit a wider (more expensive) hard stop or ride out to a worse time-stop exit later, which is visible in the 2026 YTD avg-loss widening from −8.24% to −8.88% and PF collapsing from 0.95 to 0.73. Net effect in the current OOS stretch: fewer noise stops, but each realized loss costs more, and the two effects roughly cancel or net slightly negative.

**Beat-the-benchmark bar:** SPY buy-and-hold was 28.2% (2022–24), 18.0% (2025), 11.1% (2026 YTD, partial). Per-trade avg% figures aren't directly comparable to a compounded index return (these are single-trade returns on ~11% position size, not a fully-invested return), but neither variant's per-trade edge changes that comparison in V2's favor.

**Verdict: ⚠️ NOT ENDORSED — fails the out-of-sample discipline bar.** Full-sample and in-sample results are marginally favorable, but the routine's own rule (Step 3c) requires OOS improvement-or-hold, and OOS here is worse on both avg return (0.64% vs 0.70%) and profit factor (1.08 vs 1.20). This supersedes the 2026-06-30 "direction supported, pending full sim" conditional verdict — the full sim has now been run, and it does not clear the bar. **No `strategy.md` wording is proposed this run** (the MUST NOT list bars endorsing an OOS-negative result).

**Anti-overfitting counter:** S3-V2 (wider/uncapped variant) now has 1 formal backtest (2026-07-04), verdict NOT SUPPORTED. This is a distinct variant from S3-V1 (rejected 2026-06-25) — 1 rejection each, neither is EXHAUSTED (would need 2 rejections on the *same* variant/periods). If a future week brings new evidence (e.g. a different ATR multiplier/cap combination, or a materially larger OOS sample), that would be a new variant eligible for one more test; re-running this exact V2 spec on these same three periods again would not add information and should be treated as EXHAUSTED-equivalent going forward (1 of the "twice" ceiling already used).

---

### 🔴 STRONG — carried forward unchanged from 2026-06-30 (no new trade-level evidence this week; book was FLAT all week)

- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Verdict unchanged: ✅ BACKTEST SUPPORTS (OOS identical at 0% vs −1.0%, IS quality improves). Still NOT applied by the human — `compute_pead_health.py` `HEALTH_THRESHOLD` constant confirmed still `0.0` this run. No new backtest needed (no new data since Jun-30; re-running the identical test on identical periods would violate the spirit of Gate 3 without adding evidence).
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Analytical support unchanged (GEV −$319.18, CASY −$813.58). No new instance this week (book was flat). Verdict unchanged: recommend implementing the flag.
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this week.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this week.
- **S6 — Missed pre_market scheduler-gap investigation.** Unchanged. No new gap this week (all 4 sessions of the week-of-Jun-29 ran pre_market on schedule per the weekly review).

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed NOT implemented (no orphan/stop_order_id scan logic found in `routines/market_open.md` this run).
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged.
- **M5 — Between-seasons secondary entry lane (NEW, 1 week: Jun-29).** From the week-of-2026-06-29 review: the book sat 100% cash through the entire week not because of the ELEVATED_BAR overlay (which was stale→NORMAL, so the standard 15% bar was in effect) but because of a genuine seasonal Q1/Q2 earnings desert — 0 qualifiers even at the lower bar, and the 3 fresh "beats" that did appear (GIS, NKE, MU) were correctly rejected on quality. Proposal: consider using the already-threshold-exempt analyst-revision/partnership-catalyst entry lane more actively between earnings seasons to reduce multi-week 100%-cash stretches. *Why not STRONG:* only 1 week flagged, and the review's own framing hedges it ("...OR accept the desert as by-design — the discipline correctly avoided three low-quality beats that would likely have lost"). This is speculative and not yet evidence of a costly gap (no missed-and-would-have-won trade is documented — GIS/NKE/MU were all correctly rejected for cause). *What would promote to STRONG:* a documented instance of a high-quality analyst-revision/partnership candidate that was available but not researched/traded during a desert stretch, or 2+ more weeks of the same pattern with quantified opportunity cost.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3 tighter/capped variant (V1)** — REJECTED (backtested 2026-06-25); do not re-test this specific variant. (The wider/uncapped variant V2 is a distinct proposal, tested fresh above — this is not a repeat test of a rejected variant.)

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30) | Apply: tune threshold in `compute_pead_health.py` — still not applied |
| 2 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 3 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 4 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 | Analytical — recommend | Add CHRONIC_WATCH alert to `pre_market` |
| 5 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks | Operational | Investigate trigger config; add heartbeat check |
| 6 | S3 | Wider ATR stop (V2) for high-ATR names | 🔴 STRONG | 2 weeks + MU −$808 | ⚠️ **NOT ENDORSED — fails OOS this run** | Do not apply; root-cause (MU noise stop) partially addressed via opening-range filter instead |
| 7 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 8 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 9 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 10 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 11 | M5 | Between-seasons secondary entry lane (NEW) | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence — currently hedged/speculative |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |

*(S3 moves down in rank this run — from #5 conditional to #6 rejected — now that its full-sim OOS result is in. S1/S4/S5/S2/S6 keep their 2026-06-30 ranks unchanged; no new evidence this run.)*

---

### Notes on this run

- This run reused the exact validated candidate set (`backtest_trades_PEAD_2022_2025_ENHANCED_base.csv`, `backtest_trades_PEAD_2026_YTD.csv`) as every other PEAD backtest in the repo, so the entry population is identical across V0/V1/V2 comparisons.
- `backtesting/data_cache/` was empty at the start of this run (per `.gitignore`, per-ticker pickles are never committed); OHLC paths were re-fetched from Yahoo's chart API (same approach validated in `backtest_report_ATR_STOP_VS_FLAT.md`) and are not committed here either.
- New artifacts this run: `backtesting/scripts/backtest_atr_stop_widened.py`, `backtesting/reports/backtest_report_ATR_STOP_WIDENED_V2.md`, `backtesting/reports/backtest_trades_ATR_STOP_V2_widened.csv`, `backtesting/reports/backtest_trades_ATR_STOP_V2_widened_v0.csv`.
- Proposals already implemented (not re-recommended): same-day cap, macro deferral, partial profit-lock (all confirmed since 2026-06-30), plus the two NEW implementations this run (mandatory pead_health refresh verification, opening-range entry filter).

---

## 2026-07-11 — Weekly Strategy Review

**Run time:** Sat 2026-07-11 ~10:07 ET (`Alpaca /v2/clock` `is_open=false`, `next_open` 2026-07-13 — expected for a Saturday, no market dependency for this routine).
**Routine:** `strategy_review` (market-independent — no clock gate needed).
**Reconciliation (read-only sanity check):** Alpaca `/v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (last written by `market_close` 2026-07-10 15:47 ET, reconciled 0/0 PASS at that run too) → **0/0 PASS, zero divergence.**
**pead_health.md status:** Still **STALE** — `computed_on: 2026-06-21`, `expires_on: 2026-06-28` (both < today). `universe.md` is fresh (`screened_on` 2026-07-05, `expires_on` 2026-07-12). See the new dedicated finding below — the staleness now has a diagnosed root cause, not just a recurrence count.
**SPY regime:** not re-derived this run (no new Alpaca bars pulled beyond `/v2/clock`); per the Jul-10 `market_close` log SPY closed the week at $754.94, still firmly above the ~$694 200MA (BULL). Standard `strategy.md` thresholds in effect; `HEALTH_THRESHOLD` in `compute_pead_health.py` confirmed still `0.0` (S1 not yet applied by the human).
**New source material since the 2026-07-04 review:** one new `weekly_review` entry — "Week of 2026-07-06" (Mon Jul 6 → Fri Jul 10, committed `9ae146a`). Book was FLAT/100% cash all 5 sessions (0 fills, earnings-desert continuing into early Q2 season); portfolio 0.00% vs SPY +1.35% (delta −1.35 pts). No new trade-level ($ P&L) evidence this week (no fills), but three substantial **non-lessons** research artifacts landed since the last review and are folded in per Step 1 (this routine reads the whole repo state, not only `lessons.md`, when material bears directly on open proposals): `memory/backtest_risk_sweep_2026-07-08.md` (45-combo entry-quality × stop-width sweep), `memory/stop_audit_2026-07-07.md` (hard-stop outcome audit, 8 stops), and one human edit to `memory/strategy.md` (commit `55e87ed`, "Increase max position size at entry to 20%").

---

### Anti-overfitting counters (Gate 3) — carried forward, updated

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted (only 1 rejection on this variant), but no new evidence to justify a re-test |
| **S3 — ATR stop, WIDER/uncapped variant (V2)** | **1 (2026-07-04, formal, REJECTED — fails OOS) + 1 (2026-07-08, independent parameter-sweep reproduction, explicitly "CONFIRMS S3; does NOT overturn it") = 2 rejections** | **EXHAUSTED as of this review. Do not re-backtest V2 on the 2022–2024/2025/2026 periods again without a materially new dataset (e.g. a fresh out-of-sample year) or a walk-forward/paper-trading design. Human/manual review only from here.** |
| All others (S2, S4, S5, S6, M1–M5) | 0 formal | No formal backtests — procedural/monitoring rules or insufficient evidence tier |

No *newly*-exhausted proposal this run other than S3-V2. Per Gate 3, S3-V2 is retired from the backtest queue.

---

### ✅ Already Implemented / Resolved (additions since 2026-07-04 — moved out of ranking)

*(Items 1–5 — same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter — remain implemented per the 2026-06-30/2026-07-04 entries; not repeated here.)*

6. **Max position size at entry: sizing-cap discrepancy RESOLVED (was M-adjacent, flagged Jul-06).** `git log -- memory/strategy.md` shows commit `55e87ed` ("Increase max position size at entry to 20%") — a direct human edit to the authoritative file. This confirms **20% is the intended, current value**; the "11%" figure quoted in several operational logs and the `weekly_review` routine text predates this edit and is simply stale prose in already-written log entries, not a live conflict. Per `CLAUDE.md`, `strategy.md` is authoritative and no reconciliation action against it is needed. **Residual note (informational, not actionable by this routine):** future `weekly_review`/`market_open` narrative should cite 20%, not 11%, going forward — this routine cannot edit those routine files (out of scope per its own MUST NOT list) so this is surfaced for the human/maintainer, not applied here.

7. **Mandatory `pead_health.md` refresh-verification — CONFIRMED WORKING LIVE (first real exercise, 2026-07-05).** The 2026-07-04 review noted this fix (`routines/universe_refresh.md` commit `23d9d64`) had not yet been exercised live. It now has: the 2026-07-05 `universe_refresh` run hit a genuine `compute_pead_health.py` failure (`SPY download failed after 5 retries`), and the verification step worked exactly as designed — it read back `pead_health.md`, detected `computed_on` had not advanced, logged a greppable `PEAD_HEALTH_REFRESH_MISS 2026-07-05` line to `memory/research_log.md` with full root-cause detail, and did not silently roll forward. **The detection mechanism is validated and should be considered closed as a distinct proposal.** The underlying transport failure it detected is a separate, still-open issue — see the new finding immediately below.

---

### 🔴 STRONG — new finding this run

---

#### S7 (NEW): `compute_pead_health.py` yfinance/curl_cffi transport failure — root cause now diagnosed, fix path specified

**What changed since the last review:** the Jul-06 `weekly_review` entry carried forward "fix the partial universe_refresh" as an escalated, 2-consecutive-Sunday-miss item. This routine's own read of `memory/research_log.md` (2026-07-05 entry) shows the miss is no longer a mystery — it is fully root-caused:

1. `yfinance` 1.5.1 uses `curl_cffi` (a browser-TLS-fingerprinting HTTP client) which cannot traverse this environment's re-terminating egress proxy — every request dies with `curl:(35) Recv failure: Connection reset by peer` (bypasses the proxy, hits the egress firewall directly).
2. Injecting a plain `requests.Session` into `yf.Ticker(session=...)` **was validated this run as fixing transport** — it does route through the proxy and reach Yahoo.
3. **But** Yahoo now hard-`429`-rate-limits the shared proxy egress IP across every endpoint (v8 chart, getcrumb, quoteSummary) needed for the ~500-ticker EPS-surprise history the realized-health computation requires. The `requests.Session` fix alone is therefore necessary but not sufficient.

**Evidence tier:** Judged **STRONG on an operational (not backtestable) basis** — while this is only the 2nd distinct `lessons.md`-flagged week (Jun-29 "NEW, escalated", Jul-06 "carry-forward, ESCALATED — now 2 consecutive Sunday misses, stale ~3 weeks") and causes no direct $ loss (the overlay fails open/safe to NORMAL), it now has a **named, reproducible root cause and two concrete fix candidates**, which is a materially stronger evidentiary basis than a recurring-but-undiagnosed operational gap. Distinguishing this from **S6** (missed `pre_market` scheduler sessions — a different mechanism, still 3 weeks flagged, no new instance this week since all 5 Jul-06-week sessions ran clean).

**Why not auto-applied:** this is a code/infrastructure fix to `compute_pead_health.py` and/or the egress configuration, not a `strategy.md` rule — outside this routine's scope regardless of tier (this routine's MUST NOT list bars editing any file except `backtesting/strategy_review_log.md`).

**Recommended action (human/maintainer, not this routine):**
> In `compute_pead_health.py`, pass an explicit `requests.Session()` to `yf.Ticker(..., session=...)` (or equivalent) to route yfinance traffic through the proxy instead of `curl_cffi`'s direct egress. This alone will not resolve the current staleness — Yahoo's 429 on the shared egress IP must also be addressed, e.g. by pacing/batching the ~500-ticker fetch, caching EPS-surprise history to avoid re-fetching unchanged prior-quarter data, or relocating the fetch to a non-rate-limited egress path. Until both are fixed, `pead_health.md` will keep missing its weekly refresh and the ELEVATED_BAR/NORMAL overlay will keep riding a stale (currently 3-week-old) reading — safely (fails to NORMAL), but a designed risk control remains effectively offline.

**Verdict: RECOMMEND — root cause and fix path are now well-specified; this is ready for a maintainer to pick up, unlike the vaguer "investigate the scheduler" framing this carried before.**

---

### 🔴 STRONG — carried forward unchanged from 2026-07-04 (no new $-loss evidence this week; book was FLAT all week, 0 fills)

- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Verdict unchanged: ✅ BACKTEST SUPPORTS. Confirmed **still not applied** by the human — `compute_pead_health.py` `HEALTH_THRESHOLD` constant read directly this run: still `0.0`. No new backtest run (no new data since 2026-06-30; would violate Gate 3's spirit to re-run the identical test on identical periods for no reason).
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Evidence **substantially reinforced** by `memory/stop_audit_2026-07-07.md` (new since last review, n=8 hard-stop cohort): **4 of 8 hard-stop exits (50%) are "chronic never-worked"** (AMZN, PWR, CASY, NVDA-borderline) — closing underwater a median ~75% of holding days with 4–10 consecutive underwater sessions before the mechanical −8% finally fires, cleanly separated from the 2 same-day noise stopouts (HPE, MU) which the audit found do **not** mean-revert either (both kept falling post-stop, contradicting their own contemporaneous "sell-the-news, expect a bounce" trade-log rationale). This is now the single best-evidenced STRONG proposal in the queue even though it remains a monitoring/alerting rule with no formal P&L backtest possible (per its own design — "not auto-cut"). Verdict unchanged: recommend implementing the `CHRONIC_WATCH` flag.
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this week. Note: the stop audit above independently reclassifies the GOOGL stop as "catalyst-contaminated" (bucket E, not a stop-mechanism failure), which if anything strengthens the case for a proactive EDGAR scan as the correct remedy (vs. a stop-width fix, which would not have helped GOOGL).
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this week.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, still 3 weeks flagged (May-11, Jun-17, Jun-26). **No new gap this week** — the Jul-06 week explicitly confirms all 5 sessions' `pre_market` ran on schedule, extending the clean streak to 2 consecutive weeks (Jun-29 week + Jul-06 week both had 0 gaps). Still open/unresolved (no evidence the scheduler mechanism itself was investigated), but the trend is positive.

---

### 🔴 STRONG — retired this run (EXHAUSTED, do not re-test)

- **S3 — Wider/uncapped ATR stop (V2), `max(8%, 2×ATR)`.** Independently reproduced by `memory/backtest_risk_sweep_2026-07-08.md` §4 (a 45-combo entry-quality × stop-width sweep run for an unrelated purpose — testing whether loosening entry filters changes the S3 verdict): explicit finding **"Verdict — CONFIRMS S3; does NOT overturn it."** On S3's own OOS window (2025+2026) at the current entry bar, flat −8% still beats 2.0×ATR (0.70% vs 0.64% avg, reproduced exactly from the 2026-07-04 test); across all 9 looser entry-bar combinations tested, the ATR variant's edge appears even at the *current* (unloosened) bar (so it isn't a loosening effect) and reverses on the 2026 slice. Fixed wider stops (−10%/−12%) are worse OOS at 7 of 9 bars, the classic in-sample-only overfit signature. **This is a second independent rejection of the same variant on the same periods** (2026-07-04 formal test + 2026-07-08 sweep reproduction) → **EXHAUSTED per Gate 3.** No `strategy.md` wording proposed. Do not re-test this variant again absent a materially new dataset or a walk-forward design.
- Also newly relevant: `memory/stop_audit_2026-07-07.md` independently concludes (its own words) **"None of this supports 'widen the stop' or 'the stop is broken' as a conclusion"** — a third, qualitative line of evidence pointing the same direction (chronic never-worked and catalyst-contamination, not volatility-driven noise stops, are the dominant hard-stop failure mode; see S2/S4 above for the corresponding remedies).

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged.
- **M5 — Between-seasons secondary entry lane** *(now 2 weeks: Jun-29, Jul-06)* — the Jul-06 week again saw a full 5-session earnings-desert week with 0 qualifiers (LEVI/PEP/DAL all correctly rejected on quality, not bar height). Cross-reference: `memory/backtest_risk_sweep_2026-07-08.md` independently confirms the *primary*-lane EPS/score bar should **not** be loosened (loosening overfits — raises raw OOS return but blows out MaxDD from ~−6% to −27%/−48% and consecutive losses from 5→14-22), which is indirect supporting evidence that M5's proposed remedy (lean more on the already-threshold-exempt secondary lane, not loosen the primary bar) is the more defensible lever if the human wants to address the cash-drag pattern. *Why still not STRONG:* no documented instance yet of a specific missed secondary-lane candidate (analyst-revision/partnership catalyst) that would have qualified and won — still speculative. *What would promote to STRONG:* one concrete missed-candidate instance, or a third consecutive week of the same desert pattern.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 (tighter/capped variant)** — REJECTED (2026-06-25); unchanged, 1 rejection, not re-tested.
- **S3-V2 (wider/uncapped variant)** — **NEWLY EXHAUSTED this run** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). See STRONG-retired section above for full detail.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30) | Apply: tune threshold in `compute_pead_health.py` — still not applied |
| 2 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + NEW: 50% of all hard-stops are chronic per stop-audit | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 3 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss (now reclassified catalyst-contaminated, strengthening the case) | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 4 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 5 | S7 | Fix `compute_pead_health.py` yfinance transport + Yahoo 429 (NEW) | 🔴 STRONG (operational) | 2 weeks + root cause now diagnosed | N/A — infra fix | Inject `requests.Session`; pace/relocate egress off the rate-limited IP |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks, 0 new (2 clean weeks running) | Operational | Investigate trigger config; add heartbeat check |
| 7 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 8 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 9 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 10 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 11 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested (indirect support from Jul-08 sweep) | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ EXHAUSTED-adjacent | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED (NEW)** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | **Do not re-test — human/manual review only** |

*(S3-V2 drops out of the active STRONG queue entirely this run — moved to EXHAUSTED. S2 moves up to #2 on the strength of the new stop-audit evidence. S7 is newly added at #5. S1/S4/S5/S6 keep their relative order with evidence updates as noted.)*

---

### Notes on this run

- **No fills, no new $ P&L evidence this week** (book FLAT all 5 sessions, per the Jul-06 `weekly_review` entry) — this run's new material came entirely from (a) one human edit to `strategy.md` (sizing cap, now resolved/confirmed) and (b) three ad-hoc research artifacts committed by other sessions since 2026-07-04 (`backtest_risk_sweep_2026-07-08.md`, `stop_audit_2026-07-07.md`, and the `research_log.md` PEAD_HEALTH_REFRESH_MISS root-cause entry) that this routine is required to cross-check against open proposals per Step 1/Step 2 even when they didn't originate as a `weekly_review` "Proposed rule changes" bullet.
- **`backtesting/data_cache/` remains empty** (per `.gitignore` — per-ticker pickles are never committed); no new fetch was needed this run since no new formal backtest was warranted (S3-V2 is now EXHAUSTED, S1 unchanged, nothing else crossed into STRONG-needing-a-backtest this week).
- **pead_health.md is STALE and now root-caused (S7)** — this is a genuine, unresolved gap in a designed risk control, now 3 consecutive missed Sunday refreshes (last good compute 2026-06-21). Escalate this to the human alongside S1 (both touch the same file/mechanism: S1 changes the threshold `compute_pead_health.py` compares against; S7 fixes why the script keeps failing to run at all). Fixing S7 without S1 leaves the untuned 0.0% threshold in place once data starts flowing again; fixing S1 without S7 has no effect until the script can actually compute a fresh reading.
- Proposals already implemented (not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification (now confirmed working live), opening-range entry filter (all confirmed since 2026-06-30/07-04), plus the sizing-cap discrepancy resolved this run (confirmed 20% is the human-intended value per direct `strategy.md` commit).

---

## 2026-07-18 — Weekly Strategy Review

**Run time:** Sat 2026-07-18 ~10:00 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** Alpaca `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (last written by `market_close` 2026-07-17, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** Still **STALE** — `computed_on: 2026-06-21`, `expires_on: 2026-06-28` (both far < today). Per `portfolio.md` Jul-17 close note, this is now the **8th+ consecutive session** (4th consecutive Sunday `universe_refresh`: Jun-28, Jul-05, Jul-12) that `compute_pead_health.py` failed to recompute — root cause unchanged from S7 (yfinance `curl_cffi` vs. agent-proxy transport + Yahoo 429 on shared egress IP). Fails safe to NORMAL; standard 15% bar in effect.
**SPY regime:** not re-derived this run (no new Alpaca bars pulled beyond the reconciliation call); per the Jul-17 `market_close` log SPY closed the week at $743.70/$743.28, still comfortably above the ~$684–694 200MA region last computed → **BULL**. `HEALTH_THRESHOLD` in `compute_pead_health.py` confirmed still `0.0` this run (S1 not yet applied by the human).
**New source material since the 2026-07-11 review:** one new `weekly_review` entry — "Week of 2026-07-13" (commit `098d9bb`). Book was FLAT/100% cash all 5 sessions (0 fills); portfolio **0.00%** vs SPY **−1.54%** (**+1.54 pts, OUTPERFORMED** — the first week in the current cash streak where sitting out helped rather than hurt). No new trade-level ($ P&L) evidence (no fills, no stops, no realized loss), so no existing STRONG proposal gains new *loss* evidence this run. The one substantive new item is an execution-layer observation, assessed as S8 below.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S4, S5, S6, S7, M1–M5) | 0 formal | Procedural/monitoring rules or insufficient evidence tier — no formal backtest warranted |

No newly-exhausted proposal this run; no proposal crossed into STRONG-needing-a-backtest (see Step 4 note below).

---

### ✅ Already Implemented (unchanged — confirms the loop is closing)

1. Same-day open+close counts toward weekly new-position cap.
2. Macro deferral rule (futures/10yr-yield stress → 20% EPS bar for the day).
3. Partial profit-lock at +10% trigger (sell 1/3, trail remaining 2/3 at 7%).
4. Mandatory `pead_health.md` refresh verification in `universe_refresh` (confirmed working live — correctly logged `PEAD_HEALTH_REFRESH_MISS` every week since 2026-07-05, most recently Jul-12).
5. Opening-range entry filter (Gate 6) in `market_open`.
6. Max position size at entry — 20% (human commit `55e87ed`; confirmed live in practice again this week, GS sized at ~10.2% < 20% cap before every one of its 3 defers).

---

### 🔴 STRONG Proposals

*(No proposal crossed into "needs a fresh backtest" this run — S1's OOS-supported result stands from 2026-06-30 with no new data to re-test against; S3-V2 is EXHAUSTED; everything else below is procedural/analytical, carried forward with this week's evidence check.)*

- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Verdict unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%). **Still not applied** — `HEALTH_THRESHOLD` confirmed `0.0` this run. No re-backtest (no new data since 2026-06-30).
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged — GEV −$319.18, CASY −$813.58, plus the `stop_audit_2026-07-07.md` finding that 50% of all hard-stops are chronic. No new instance this week (book flat, 0 fills). Verdict unchanged: recommend implementing the `CHRONIC_WATCH` flag in `pre_market`.
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this week.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this week.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, still 3 weeks originally flagged (May-11, Jun-17, Jun-26) — but **now 3 consecutive clean weeks running** (Jun-29, Jul-06, Jul-13 all ran all 5 sessions on schedule). The trend continues to be positive, but the underlying scheduler mechanism was never actually investigated/confirmed fixed — a clean streak is not the same as a diagnosed root cause. Keep open at STRONG tier (documented historical evidence stands) but note the risk of the issue quietly recurring is lower than it looked in June.
- **S7 — `compute_pead_health.py` yfinance/curl_cffi transport failure.** Unchanged and **escalating**: now a 4th consecutive Sunday miss (Jun-28, Jul-05, Jul-12), 8th+ consecutive session flagging it per `portfolio.md`. Root cause and fix path remain as specified 2026-07-11 (inject `requests.Session` into `yf.Ticker`; separately address Yahoo's 429 on the shared egress IP via pacing/caching/relocation). This is now the longest-running unresolved item in the queue and the routine's read-only view cannot fix it (code/infra change, out of this routine's scope). Recommend the human prioritize this alongside S1 — S1 has no effect until S7 restores fresh health data.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged.
- **M5 — Between-seasons secondary entry lane** *(still 2 weeks: Jun-29, Jul-06)* — no new instance this week; GS was a primary-lane (earnings-driven) qualifier, not a secondary-lane one, so it neither promotes nor contradicts M5.
- **S8 (NEW): Review the intraday execution micro-gates vs. fresh-print PEAD entries.** From the week-of-2026-07-13 review: Gate 6d (opening-range width > 0.5×ATR) and Gate 4 (price < 21-day EMA) deferred the week's only qualifier — GS, a +45.1% EPS beat / 5-quarter streak / record quarter — on 3 consecutive sessions (Jul-15, Jul-16, Jul-17), extending the cash streak with a valid signal in hand never filled. **Tiering call (explicit, since `lessons.md` framed this as "the headline of the week"):** this is scored **MODERATE, not STRONG**, because none of the three STRONG criteria in Gate 3/Step 3 are met yet — it has been flagged in only **1** distinct week (not 3+), there is **no backtest** behind it, and GS was never filled so there is **no documented real-money loss** (this is an opportunity-cost/give-up, not a realized loss — distinguishable from S2/S4/S5 which each have a concrete $-loss precedent). The reasoning in the underlying weekly_review entry is sound and the tension it identifies (fresh-print PEAD names structurally trip opening-range and EMA guards in the exact window drift is strongest) is a real one worth tracking. *What would promote to STRONG:* a second distinct week where a comparable high-conviction fresh-print qualifier is deferred by the same gates, OR a lightweight backtest quantifying the drift given up across historical Gate-6d/Gate-4 defers on qualifying signals, OR a documented instance where the deferred name would have been profitable had it filled (turning opportunity cost into a quantifiable number). Until then: monitor, do not act.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30) | Apply: tune threshold in `compute_pead_health.py` — still not applied |
| 2 | S7 | Fix `compute_pead_health.py` yfinance transport + Yahoo 429 | 🔴 STRONG (operational) | 4 consecutive Sunday misses, root cause diagnosed | N/A — infra fix | Inject `requests.Session`; pace/relocate egress off the rate-limited IP. Blocks S1 from mattering until fixed. |
| 3 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + 50% of all hard-stops chronic (stop-audit) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 4 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 5 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks, now 3 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; risk trending down but unconfirmed |
| 7 | S8 | Execution micro-gates vs fresh-print entries (NEW) | 🟡 MODERATE | 1 week, opportunity cost only, no realized loss | Not backtested | Monitor for a 2nd instance or quantify give-up before acting |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 12 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |

*(S7 moves up to #2 this run given its escalating duration and the fact it structurally blocks S1 from having any effect. S1/S2/S4/S5/S6 keep their relative standing. S8 enters at #7 as MODERATE, not STRONG — see tiering rationale above.)*

---

### Notes on this run

- **No fills, no new $ P&L evidence this week** (book FLAT all 5 sessions, per the Jul-13 `weekly_review` entry, commit `098d9bb`) — the only new material this run is the execution-micro-gate observation (S8) and the continued escalation of the pead_health staleness (S7).
- **No formal backtest was run this session.** Per Step 4/Gate 3, backtesting is reserved for STRONG proposals with a mechanical rule to test: S1 already has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S4/S5/S6/S7 are procedural/monitoring rules with no mechanical backtest possible; S8 is MODERATE and per the routine's own MUST NOT list, MODERATE proposals are not backtested.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** Alpaca `/v2/positions` = `[]` matches `portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **Escalation flag for the human:** S1 and S7 are coupled — S7 (transport fix) must land before S1 (threshold retune) can have any live effect, since `compute_pead_health.py` cannot produce a fresh reading until the transport issue is fixed. Both remain the two highest-value, lowest-risk items in the queue and neither has been applied yet.
- Proposals already implemented (not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, sizing-cap discrepancy resolution (20%) — all confirmed unchanged since prior reviews.

---

## 2026-07-25 — Weekly Strategy Review

**Run time:** Sat 2026-07-25 ~10:00 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (last written by `market_close` 2026-07-24, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** **FRESH & NORMAL** — `computed_on: 2026-07-19`, `expires_on: 2026-07-26` (both current), `realized_health_60d +1.225%`, `n=318`, `health_ok=true`. This is the first review to run since the transport fix landed (2026-07-19) — see S7 resolution below.
**SPY regime:** BULL per the most recent computed reading (Jul 21 close $748.155 > 200MA $693.44, +7.9%); `HEALTH_THRESHOLD` in `compute_pead_health.py` confirmed still `0.0` this run (S1 not yet applied by the human).
**New source material since the 2026-07-18 review:** one new `weekly_review` entry — "Week of 2026-07-20" (commit `31cc641`). Book was FLAT/100% cash all 5 sessions (0 fills); portfolio **0.00%** vs SPY **−0.59%** (**+0.59 pts, OUTPERFORMED**). No new trade-level ($ P&L) evidence this run (no fills, no stops). Two substantive developments: (1) the `pead_health.md` staleness bug (S7) is now confirmed fixed and live (Jul-19 `universe_refresh`, commit `f3b3d74`, root cause: yfinance `curl_cffi` vs. the TLS-re-terminating proxy — fixed via `YF_DISABLE_CURL_CFFI=1`); (2) INTC reported a ~+100% Q2 EPS beat Jul 23 AC, deferred day-0 (incomplete a–i, 0 completed drift days), and is flagged `#1 priority for Mon Jul 27 pre_market` — a high-ATR semiconductor name that will simultaneously test the (already-EXHAUSTED) wider-ATR-stop proposal and the (still-MODERATE) execution-micro-gate proposal once it re-screens.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S4, S5, S6, S8, M1–M5) | 0 formal | Procedural/monitoring rules or insufficient evidence tier — no formal backtest warranted |

No newly-exhausted proposal this run; no proposal crossed into STRONG-needing-a-backtest (no new mechanical-rule evidence this week — see Step 4 note below). **S7 is retired from the queue entirely this run (RESOLVED, not exhausted)** — it was an infra/operational fix, never a backtestable mechanical rule, and it is now confirmed shipped and working.

---

### ✅ Already Implemented / Resolved (additions since 2026-07-18 — moved out of ranking)

*(Items 1–6 — same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20% — remain implemented per prior entries; not repeated here.)*

7. **S7 RESOLVED — `compute_pead_health.py` yfinance/curl_cffi transport failure, fixed and confirmed live.** The 2026-07-19 `universe_refresh` (commit `f3b3d74`) applied `YF_DISABLE_CURL_CFFI=1` (+ `lxml`) so yfinance routes through the plain-`requests` fallback instead of `curl_cffi`, which the agent proxy was resetting. Effect verified directly: `pead_health.md` now shows `computed_on: 2026-07-19`, posture flipped **ELEVATED_BAR → NORMAL** (realized_health_60d +1.225%, n=318, health_ok=true), and it remained the live, unexpired reading through the entire week of 2026-07-20 → 2026-07-24 (expires 2026-07-26). This closes out the item that was escalating for 6+ consecutive weeks (Jun-29 → Jul-18). **Residual note (informational, human/maintainer action, not this routine's scope):** the fix so far is a runtime env var (`YF_DISABLE_CURL_CFFI=1`), not a committed code change — confirm it is set as a durable environment variable in the routine's execution environment (not just exported ad hoc in the session that applied it on Jul-19) so it survives a fresh container/session. If the routine environment resets the var, this bug will silently recur.

---

### 🔴 STRONG Proposals — carried forward unchanged (no new $-loss evidence this week; book was FLAT all week, 0 fills)

- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Verdict unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%). **Still not applied** — `HEALTH_THRESHOLD` confirmed `0.0` this run. **Status change: now UNBLOCKED** — with S7 resolved and `pead_health.md` producing fresh weekly readings again, applying this threshold would take live effect for the first time since it was recommended (2026-06-30). No re-backtest (no new data since 2026-06-30; re-running the identical test on identical periods would add no information). This and S7-durability (above) are jointly the two highest-priority items for the human this week.
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged — GEV −$319.18, CASY −$813.58, plus the `stop_audit_2026-07-07.md` finding that 50% of all hard-stops are chronic. No new instance this week (book flat, 0 fills, no open positions to ever go chronic). Verdict unchanged: recommend implementing the `CHRONIC_WATCH` flag in `pre_market`.
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this week.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this week. **Directly relevant next week:** if INTC (a semiconductor name) is entered Monday per its #1-priority flag, this scan would apply to it as an open position.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, still 3 weeks originally flagged (May-11, Jun-17, Jun-26) — now **4 consecutive clean weeks running** (Jun-29, Jul-06, Jul-13, Jul-20 all ran all 5 sessions on schedule per commit history and each week's `weekly_review`). The underlying scheduler mechanism was still never actually investigated/root-caused, so this stays open at STRONG tier on its historical evidence, but the live recurrence risk continues to look lower than it did in June.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged.
- **M5 — Between-seasons secondary entry lane** *(still 2 weeks: Jun-29, Jul-06)* — no new instance this week; this week's rejections (COF, GM, TRV, BLK, TFC, ISRG) were all primary-lane earnings-driven candidates correctly rejected on quality, not a desert/secondary-lane situation.
- **S8 — Execution micro-gates vs. fresh-print PEAD entries** *(still 1 week: Jul-13, GS precedent)* — unchanged; no new instance this week. INTC was deferred day-0 for incomplete a–i (0 completed drift days), which is a different mechanism than the Gate 6d/Gate 4 defers that hit GS — so this week does NOT count as a second flag. **However, INTC is a live, explicitly-flagged setup for Monday 2026-07-27**, and if it clears the primary screen and then gets deferred by Gate 6d (chaotic opening range) or Gate 4 (21-day EMA) the way GS was, that would be the second distinct-week instance needed to promote S8 to STRONG. Watch directly next review.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. **Relevant next week:** if INTC enters and its ATR is high, per this EXHAUSTED verdict the flat −8% stop should still be used as-is — do not improvise a wider stop on the fly; the backtest evidence says it doesn't help OOS.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); **now unblocked (S7 resolved)** | Apply: tune threshold in `compute_pead_health.py` — still not applied, now would take live effect |
| 2 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + 50% of all hard-stops chronic (stop-audit) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 3 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 4 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions — directly relevant if INTC enters |
| 5 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks, now 4 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; risk trending down but unconfirmed |
| 6 | S8 | Execution micro-gates vs fresh-print entries | 🟡 MODERATE | 1 week, opportunity cost only, no realized loss | Not backtested | INTC Monday is the live test for a 2nd instance |
| 7 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 8 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 9 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 10 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 11 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only; use flat −8% on INTC |
| — | S7 | pead_health transport fix | ✅ **RESOLVED (moved to Already Implemented)** | — | — | Confirm `YF_DISABLE_CURL_CFFI=1` is durably set in the environment |

*(S7 exits the ranked queue entirely this run — moved to Already Implemented. S1 moves up to #1 given it is now unblocked and actionable for the first time since 2026-06-30 — S2/S4/S5/S6 hold their relative order. S8 remains MODERATE at #6, one live instance away from promotion.)*

---

### Notes on this run

- **No fills, no new $ P&L evidence this week** (book FLAT all 5 sessions, per the Jul-20 `weekly_review` entry, commit `31cc641`) — the substantive developments this run are the S7 resolution (confirmed via direct read of `pead_health.md` frontmatter) and the forward-looking INTC flag, which does not yet promote either S3 (EXHAUSTED, stays retired) or S8 (still only 1 week) but is worth watching at the next review.
- **No formal backtest was run this session.** Per Step 4/Gate 3, backtesting is reserved for STRONG proposals with a mechanical rule to test: S1 already has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S4/S5/S6 are procedural/monitoring rules with no mechanical backtest possible; S8 is MODERATE and per the routine's own MUST NOT list, MODERATE proposals are not backtested.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run. `backtesting/scripts/` has no new scripts since the 2026-07-18 review (confirmed via `git log` on the directory).
- **Reconciliation:** `GET /v2/positions` = `[]` matches `memory/portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** since the last human edit (commit `55e87ed`, sizing cap to 20%) — confirmed via `git log -- memory/strategy.md`; no new proposal has been applied by the human this week, so S1/S2/S4/S5/S6/S8 all remain open exactly as ranked above.
- Proposals already implemented (not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, sizing-cap discrepancy resolution (20%), and (NEW this run) the pead_health transport fix (S7) — all confirmed unchanged/resolved since prior reviews.

---

## 2026-08-01 — Weekly Strategy Review

**Run time:** Sat 2026-08-01 ~14:15 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (last written by `market_close` 2026-07-31, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** **STALE — REGRESSED.** `computed_on: 2026-07-19`, `expires_on: 2026-07-26` — both now 6+ days past expiry (today 2026-08-01). Confirmed by direct read of the file's frontmatter this run. This **reverses last week's "S7 RESOLVED" call** — see S7 below.
**SPY regime:** not re-derived this run (no new Alpaca bars pulled beyond reconciliation); per the last computed reading (Jul 21 close $748.155 > 200MA $693.44) and the Jul-31 `market_close` log (SPY $746.79), still comfortably **BULL**. `HEALTH_THRESHOLD` in `compute_pead_health.py` confirmed still `0.0` this run (S1 not yet applied by the human).
**`memory/strategy.md`:** unchanged since the last human edit (still 20% sizing cap, 8 concurrent, 5/week base cap) — content matches the prior review's confirmed state; no new human edit this week.
**New source material since the 2026-07-25 review:** one new `weekly_review` entry — "Week of 2026-07-27" (commit `a6fce3a`, Mon Jul 27 → Fri Jul 31). Book was FLAT/100% cash all 5 sessions (0 fills); portfolio **0.00%** vs SPY **+1.07%** (**−1.07 pts, UNDERPERFORMED**). Two substantive developments this run:
1. **After a ~5-week 0-qualifier drought, PWR and AMZN both cleared the fundamental screen Jul 31 — the first buys planned since the MU stop-out Jun 25 — and BOTH were deferred at market_open by the intraday execution micro-gates (Gate 6d/6e).** This is the second distinct-week instance of the same gate family blocking fresh-print qualifiers (GS 3× the week of Jul-13, now PWR+AMZN together Jul-31) and crosses the proposal into STRONG tier for the first time (see S8 below).
2. **The `pead_health.md` transport fix (S7) did not survive into a fresh environment** — the Jul-26 `universe_refresh` rebuilt `universe.md` but did not recompute `pead_health.md` (still shows `computed_on: 2026-07-19`), because `YF_DISABLE_CURL_CFFI=1` was applied at runtime only, not durably. Confirmed independently this run via direct file read (see pead_health.md status above). This reopens S7.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S4, S5, S6, S7, S8, M1–M5) | 0 formal | Procedural/monitoring rules, operational fix, or a mechanism with no daily-bar-backtestable proxy (S8 — see Step 4 note below) |

**⚠️ Anti-overfitting hygiene note:** `memory/lessons.md`'s "Week of 2026-07-27" entry again lists "volatility-scaled stop width for high-ATR names" in its carry-forward proposal list without noting it is EXHAUSTED (rejected twice: 2026-07-04 formal backtest + 2026-07-08 independent reproduction, both OOS-negative). Per Gate 3 this routine **did not re-test it** this run — flagging the discrepancy so a future run (or the human) doesn't mistake the lessons.md carry-forward listing for still-open, untested evidence. If a future high-ATR semiconductor name (INTC precedent) prompts a fresh proposal for this pattern, it needs a materially new dataset or a walk-forward/paper-trading design before any re-test — not a rerun of 2022–2024/2025/2026 on the same rule.

---

### ✅ Already Implemented (unchanged)

*(Items 1–6 — same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20% — remain implemented per prior entries; not repeated here.)*

---

### 🔴 STRONG Proposals

- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Verdict unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%). **Still not applied** — `HEALTH_THRESHOLD` confirmed `0.0` this run. **Re-blocked**: S7 regressed, so a threshold change would again have no live effect until `pead_health.md` is producing fresh weekly readings. No re-backtest (no new data since 2026-06-30; re-running the identical test on identical periods would add no information).
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged — GEV −$319.18, CASY −$813.58, plus the `stop_audit_2026-07-07.md` finding that 50% of all hard-stops are chronic. No new instance this week (book flat, 0 fills). Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market` (not auto-cut).
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this week.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this week.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks (May-11, Jun-17, Jun-26) — now **6 consecutive clean weeks running** (Jun-29 through Jul-27, all ran all 5 sessions on schedule per commit history). Root cause still never formally investigated, so this stays open at STRONG tier on its historical evidence, but live recurrence risk continues to look low.
- **S7 — `compute_pead_health.py` transport fix — REOPENED (regressed).** Was marked RESOLVED last review (2026-07-25) based on the Jul-19 fix holding through Jul-20→24. **That call is now contradicted by direct evidence**: `pead_health.md` frontmatter confirmed stale this run (`computed_on: 2026-07-19`, `expires_on: 2026-07-26`, unchanged since the fix — the Jul-26 `universe_refresh` did not recompute it). Root cause unchanged from 2026-07-11 diagnosis (`YF_DISABLE_CURL_CFFI=1` set at runtime only, not durably in the routine environment). Recommend the human (i) set `YF_DISABLE_CURL_CFFI=1` (+`lxml`) as a **durable environment variable**, not a per-run export, and (ii) add a `universe_refresh` self-check that aborts/flags if `pead_health.md`'s `computed_on` does not advance to the run date — this would have caught the Jul-26 regression immediately instead of it running stale for a second full week. Fails safe today (stale → NORMAL posture, standard thresholds), but a designed risk control is offline again, and it structurally blocks S1 from having any live effect.
- **S8 — Execution micro-gates (Gate 6d/6e) vs. fresh-print PEAD entries — PROMOTED to STRONG this run (first time).** Now flagged across 3 distinct `lessons.md` weeks (Jul-13 GS 3×, Jul-20 carry-forward, Jul-27 escalated — PWR+AMZN together), and the underlying Gate 6d/6e mechanism has now independently fired on two separate occasions (GS Jul-13/15/16/17; PWR+AMZN Jul-31) deferring 100% of fresh-print qualifiers screened since Gate 6 shipped (commit `e36ad29`, 2026-06-25). No realized $-loss (nothing was ever filled — pure opportunity cost), but the pattern is now structural, not a one-off. **Backtest attempted, blocked by an infrastructure gap, not by evidence quality:** Gate 6d/6e require Alpaca 5-minute intraday bars (`09:30–09:45 ET` opening range; see `routines/market_open.md` Gate 6) to compute Opening Range High/Low and range-vs-ATR width. The existing backtest engine (`backtest_pead_2026_ytd.py` and everything under `backtesting/scripts/`) is built entirely on **daily** OHLC bars from yfinance and has no intraday data source — confirmed by inspecting `bt_common.py` and the full `scripts/` directory; no intraday-capable script exists. A same-day daily-bar proxy (e.g. gap % vs. ATR) would not faithfully represent a 15-minute opening-range/breakout gate and risks producing a misleading low-confidence result — not attempted, per the routine's own standard against noise backtests on thin/mismatched methodology. **Recommend the human decide procedurally between (a) accept the gates as by-design chaotic-open protection, or (b) add a high-conviction override for fresh-print qualifiers (resting limit at/below prior close, waive Gate 6d/6e for the first N sessions post-beat, or a VWAP/mid-morning re-check instead of the 09:50 snapshot) — or (c) commission a new intraday-bar backtest script (would need Alpaca or another 5-min-bar source, not yfinance) before this can get a real out-of-sample validation.** This is now the single largest deployment blocker in the live book — 2 of 2 qualifying opportunities since Gate 6 shipped were deferred, not filled.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged.
- **M5 — Between-seasons secondary entry lane** *(still 2 weeks: Jun-29, Jul-06)* — no new instance this week (book flat, no rejections to classify).

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. `lessons.md` is still carrying this forward as a pending item as of Jul-27 — see the anti-overfitting hygiene note above.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG (new) | 3 weeks, 2× independent Gate-6d/6e defer instances (GS, PWR+AMZN), 100% of fresh-print qualifiers blocked since Jun-25 | Blocked — needs intraday-bar backtest infra (does not exist) | Human decision: accept gates as-is, add high-conviction override, or commission intraday backtest tooling |
| 2 | S7 | Fix `compute_pead_health.py` transport durably | 🔴 STRONG (reopened) | Regressed after 1 week; 2nd full staleness cycle | N/A — infra fix | Set `YF_DISABLE_CURL_CFFI=1`+`lxml` as a durable env var; add a `universe_refresh` self-check on `computed_on` advancing |
| 3 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); re-blocked by S7 regression | Apply: tune threshold in `compute_pead_health.py` — has no live effect until S7 is durably fixed |
| 4 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + 50% of all hard-stops chronic (stop-audit) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 5 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 6 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 7 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks, now 6 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; risk trending down but unconfirmed |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 12 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only; lessons.md still lists it as pending, correct via this note |

*(S8 enters the queue at #1 this run — first time promoted to STRONG, and it's the most consequential open item: it's actively blocking every fill the strategy has produced a qualifier for since Jun-25. S7 re-enters at #2 (regressed). S1 drops to #3, re-blocked by the S7 regression. S2/S4/S5/S6 hold their relative order.)*

---

### Notes on this run

- **No formal numeric backtest was run this session.** S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED (correctly not re-tested despite lessons.md still listing it as pending — see hygiene note above); S2/S4/S5/S6/S7 are procedural/operational with no mechanical backtest possible; S8 crossed into STRONG for the first time this run but is blocked by a genuine infrastructure gap (no intraday-bar data source in the backtest engine) rather than an evidence-quality problem — attempting a daily-bar proxy was considered and rejected as methodologically unsound (see S8 above).
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run. `backtesting/scripts/` has no new scripts since the 2026-07-25 review.
- **Reconciliation:** `GET /v2/positions` = `[]` matches `memory/portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** since the last human edit — confirmed by content inspection (20% sizing cap, 8 concurrent, unchanged risk/entry/exit rules); no new proposal has been applied by the human this week, so S1/S2/S4/S5/S6/S7/S8 all remain open exactly as ranked above.
- **Correction to last week's log:** the 2026-07-25 entry moved S7 to "Already Implemented / Resolved." That call is superseded by this run's direct evidence (`pead_health.md` still stale). S7 is reopened above and returned to the ranked STRONG queue.
- Proposals already implemented (not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, sizing-cap discrepancy resolution (20%).

---

## 2026-08-15 — Weekly Strategy Review

**Run time:** Sat 2026-08-15 ~14:30 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = EME 13 @ avg $834.12 (current $836.29, unrealized +$28.21/+0.26%) MATCHES `memory/portfolio.md` exactly → **1/1 PASS, zero divergence.**
**pead_health.md status:** **STALE.** `computed_on: 2026-08-02`, `expires_on: 2026-08-09` — 6 days past expiry as of this run. Confirmed by direct read of the file's frontmatter. This is the state the Aug-10 `weekly_review` entry flagged (Aug-9 `universe_refresh` recompute missed on a Yahoo HTTP 429) and it has not been corrected since — see S7 below. Posture on file is still `NORMAL` (last-known reading, fails safe — does not raise the bar, does not halt).
**SPY regime:** not re-derived this run (no new Alpaca bars pulled beyond reconciliation, per this routine's scope); per the last computed reading in `pead_health.md` (Aug 2 close $747.03 > 200MA $697.41) and the Aug-14 `weekly_review` log (SPY $776.30), still comfortably **BULL**.
**`memory/strategy.md`:** unchanged since inception (`git log -- memory/strategy.md` shows a single commit, `dd2271d`, which created the file — no human edit since). Content confirmed identical to the Aug-01 review's read: 20% sizing cap, 8 concurrent, 5/week base cap, all risk/entry/exit rules unchanged.
**New source material since the 2026-08-01 review:** two new `weekly_review` entries — "Week of 2026-08-03" (commit range through EME fill Aug 5) and "Week of 2026-08-10" (commit range through Aug 14 close). Highlights:
1. **EME filled Aug 5** — the first actual fill since the MU stop-out Jun 25 (~6-week drought broken). Deferred twice on Gate 6e first, then passed a genuinely clean opening-range breakout. Position is now 1/8, ~11% of equity, currently +0.26% unrealized (recovered from −1.0% to −3.1% intraweek).
2. **Week of Aug 3 was the worst relative week in the log**: portfolio −0.11% vs SPY +3.53% (**−3.64 pts**), driven almost entirely by ~89% cash while SPY rallied to record highs. LLY (the week's top pick, 8/10) and CAT were both gate-deferred and never filled.
3. **Week of Aug 10 (quiet, range-bound)**: portfolio +0.15% vs SPY +0.41% (−0.26 pts) — far tighter tracking since SPY itself was flat. LLY was deferred **6 consecutive sessions** (Aug 7–14) by the same Gate 6d/6e/Gate-4 family — the single highest-conviction pick on the board never got filled.
4. **pead_health.md recompute failed again at the Aug-9 `universe_refresh`** (Yahoo HTTP 429 this time, vs. the git-transport bug in July) — 2nd consecutive failed persist, different root cause each time. Still stale as of this run.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new backtests run this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S4, S5, S6, S7, S8, S9, M1–M5) | 0 formal | Procedural/monitoring/documentation rules, or a mechanism with no daily-bar-backtestable proxy (S8) |

---

### ✅ Already Implemented

*(Unchanged: same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20%.)*

**Correction to prior reviews:** entries since 2026-06-30 have listed "sizing-cap discrepancy resolution (20%)" here as resolved. That is only half true — confirming **which value is authoritative** (strategy.md's 20%) was resolved, and live sizing has correctly used 20% since. But the actual documentation bug — `routines/weekly_review.md` line 32 still auditing rule adherence against an **11% cap** — was never fixed and has now been re-flagged in `lessons.md` for **six consecutive distinct weeks** (Jul-06, Jul-13, Jul-20, Jul-27, Aug-03, Aug-10). This item is **reopened** below as **S9**; it should not have been marked implemented.

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e/Gate-4) vs. fresh-print PEAD entries.** Now flagged across **5 distinct `lessons.md` weeks** (Jul-13, Jul-20, Jul-27, Aug-03, Aug-10) and remains the dominant deployment blocker. Evidence sharpened this run in both directions: EME's clean Aug-5 fill proves the gates are a *filter*, not a *wall* — they pass genuinely narrow-OR breakouts. But the cost is now realized, not hypothetical: the **Aug-3 week logged −3.64 pts, the worst relative week on record**, with the 8/10 top pick (LLY) and CAT both deferred on a +3.53% SPY week; LLY has since been deferred **6 consecutive sessions** (Aug 7–14). **Backtest still blocked by the same infrastructure gap** confirmed at the 2026-08-01 review: Gate 6d/6e require Alpaca 5-minute intraday bars, and no intraday-capable script exists anywhere in `backtesting/scripts/` (confirmed no new scripts added since 2026-07-25 via directory listing). A daily-bar proxy remains methodologically unsound for the same reasons noted previously — not attempted. **Recommend the human decide between:** (a) accept the gates as by-design chaotic-open protection, (b) add a partial/staggered entry for a repeatedly-deferred top pick (a fraction of target size on first Gate-6 defer, or a resting limit at/below prior close — reinforced by both new weeks' recommendations), or (c) commission an intraday-bar backtest script (needs Alpaca or another 5-min-bar source) before this can get real out-of-sample validation. This is an execution-layer (`market_open`) tuning decision, not a `strategy.md` change.
- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability — still open, 2nd distinct failure mode.** Regressed a 3rd time overall: after the July git-transport/`curl_cffi` bug, the Aug-9 `universe_refresh` recompute missed again on a **Yahoo HTTP 429 rate-limit** — a different root cause than before, meaning the underlying data path is fragile in more than one way. `pead_health.md` confirmed stale this run (`computed_on: 2026-08-02`, 6 days past expiry). Fails safe today (stale → last-known `NORMAL` posture, does not halt or raise the bar incorrectly), but the control has now failed to persist twice in six weeks. Recommend the human: (i) add retry/backoff plus a fallback data source to the earnings pull so a single 429 doesn't skip the whole recompute, and (ii) add a loud abort/re-flag (Discord alert, not just a commit message) in `universe_refresh` when `computed_on` fails to advance to the run date — currently the only visible signal is buried in commit text. This also continues to block S1 from having any live effect (see below).
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%) — REOPENED, incorrectly marked resolved.** First flagged 2026-07-06, now recurring for **six consecutive distinct weeks** (Jul-06, Jul-13, Jul-20, Jul-27, Aug-03, Aug-10) — comfortably clears the 3-week STRONG bar. `memory/strategy.md` §Capital & sizing has read **20%** since inception; `routines/weekly_review.md` line 32 still reads *"Did any run breach sizing (**11%** cap per `strategy.md`)..."* — a stale, incorrect cross-reference to the authoritative file. No trading breach has occurred from this yet (EME's 11.03%/11.1% sizings happened to land right at the old stale number), but every `weekly_review` since Jul-06 has been auditing rule adherence against the wrong ceiling, which is a real audit-integrity risk, not just cosmetic — a future position sized between 11% and 20% would be correctly compliant with `strategy.md` but could read as a false "breach" against the routine's own stated cap. This is a **one-line text fix**: change `routines/weekly_review.md` line 32's "11%" to "20%". `strategy_review` cannot make this edit itself (routine files are out of scope per this routine's MUST NOT list) — flagging for direct human edit.
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, 2026-06-30). `HEALTH_THRESHOLD` confirmed still `0.0` in `compute_pead_health.py` this run — **still not applied**. No re-backtest (no new data since 2026-06-30). **Still blocked**: applying this threshold has no live effect while `pead_health.md` is stale (S7 above) and the compute path is unreliable.
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged evidence base (GEV −$319.18, CASY −$813.58, `stop_audit_2026-07-07.md` — 50% of hard-stops chronic). No new instance this cycle: EME was flagged as a watch case in the Aug-03 review (underwater 3 sessions) but **de-escalated in the Aug-10 week** — turned marginally green (+0.34%) for the first time since entry. Verdict unchanged: recommend a `CHRONIC_WATCH` surface flag in `pre_market` (not auto-cut).
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance in either new week.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance in either new week (book has been Industrials-only via EME).
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks (May-11, Jun-17, Jun-26) — now **8 consecutive clean weeks running** (Jun-29 through Aug-14, all sessions ran on schedule per commit history and this run's read of the two new weekly_review entries, both of which explicitly note no scheduler gaps). Root cause still never formally investigated, so this stays open at STRONG tier on its historical evidence, but live recurrence risk continues to trend toward negligible.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented; no new instance.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 1/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance (no sizing corrections needed either new week).
- **M5 — Between-seasons secondary entry lane** *(still 2 weeks: Jun-29, Jul-06)* — no new instance; both new weeks' rejections/defers were primary-lane earnings-driven candidates (LLY, CAT, PLTR), not a desert/secondary-lane situation.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. No high-ATR name has entered since (EME is a moderate-ATR Industrials name); nothing to re-flag this run.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 5 weeks; EME clean fill + LLY 6-session block + realized −3.64pt week | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as-is, add partial/staggered override, or commission intraday backtest tooling |
| 2 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG | Regressed 3rd time overall, 2nd distinct root cause (Yahoo 429) | N/A — infra fix | Add retry/backoff + fallback data source; add loud Discord abort/re-flag on stale `computed_on` |
| 3 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG (reopened) | 6 consecutive weeks (Jul-06 → Aug-10); falsely marked resolved since 2026-06-30 | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 4 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); still blocked by S7 | Apply in `compute_pead_health.py` once S7 is durably fixed |
| 5 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + stop-audit; EME instance de-escalated this cycle | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 6 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 7 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 8 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 8 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 9 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 10 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 11 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 12 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 13 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |

*(S8 holds #1 — still the single largest deployment blocker, now with a concrete realized cost (−3.64 pts). S7 holds #2 (still open, new failure mode). **S9 enters at #3** — reopened this run after being incorrectly marked resolved for seven straight reviews; it's the cheapest fix on the whole board (one line) and has the longest unbroken flag streak (6 weeks) of any item that hasn't already been actioned. S1/S2/S4/S5/S6 hold their relative order, shifted down one slot each for S9's insertion.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S4/S5/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap (no new scripts added to `backtesting/scripts/` since 2026-07-25, confirmed via directory listing this run).
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = EME 13 @ $834.12 matches `memory/portfolio.md` exactly — 1/1 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged since inception** — confirmed via `git log -- memory/strategy.md` (single commit, `dd2271d`, no subsequent human edits) and direct content comparison against the 2026-08-01 review's read. No new proposal has been applied by the human this cycle, so S1/S2/S4/S5/S6/S7/S8 all remain open exactly as ranked above, plus the newly reopened S9.
- **Correction to the running log's "Already Implemented" section** (see above): the sizing-cap item was only half-resolved — the authoritative value (20%) was confirmed, but the stale routine-text cross-reference (11%) was never fixed and has kept recurring in `lessons.md` for six straight weeks. Reopened as S9 this run; future reviews should track it there until the human edits `routines/weekly_review.md`, not re-list it under Already Implemented.
- Proposals still correctly implemented (unchanged, not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20%.

---

## 2026-08-22 — Weekly Strategy Review

**Run time:** Sat 2026-08-22 ~market-independent (no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = EME 13 @ avg $834.12 (current $776.62, unrealized −$747.50 / −6.89%) MATCHES `memory/portfolio.md` exactly → **1/1 PASS, zero divergence.** Account ACTIVE, trading_blocked=false, equity $97,519.47, cash $87,423.41 (89.6%).
**pead_health.md status:** **FRESH & NORMAL.** `computed_on: 2026-08-16`, `expires_on: 2026-08-23` (still current — expires tomorrow). `realized_health_60d_pct: 0.906`, `n=113`, `health_threshold_pct: 0.0`, `health_ok: true`. This recompute held through the full week of Aug-17→Aug-21 without lapsing — first clean full-week hold since the Aug-9 regression.
**SPY regime:** per `pead_health.md`'s last computed reading (SPY $766.34 area > 200MA $702.75) and the Aug-21 `market_close` log (SPY $766.45), still **BULL**.
**`memory/strategy.md`:** unchanged. `git log -- memory/strategy.md` now shows a single commit (`f14d1a7`, dated 2026-08-07, message unrelated to strategy.md — a file-recreation artifact from one of the repo's recurring divergent-clone/history-rewrite incidents noted throughout `portfolio.md`'s INFRA NOTEs, not a new edit). Content diffed byte-for-byte against the 2026-08-15 review's read: identical (20% sizing cap, 8 concurrent, 5/week base cap, all risk/entry/exit rules unchanged). No human edit this cycle.
**New source material since the 2026-08-15 review:** one new `weekly_review` entry — "Week of 2026-08-17" (Mon Aug 17 → Fri Aug 21, committed `e0980e0`). Portfolio **−0.79%** vs SPY **−1.37%** (**+0.58 pts, OUTPERFORMED** — cash cushion helped on a down week, the mirror image of the Aug-3 week). 0 fills, 0 closed trades; book unchanged at EME 13 @ $834.12 (1/8, ~89.6% cash) all week. Two developments:
1. **EME round-tripped from +0.34% (Aug-14) back to −6.89% (Aug-21 close)** — a broad risk-off week (SPY −1.37%), not a company-specific event; thesis still intact (no guidance cut/miss/fraud). Hard-stop cushion compressed to **1.19%** as of this review's live Alpaca read ($776.62 vs stop $767.39) — the "never-worked / chronic-underwater" pattern (GEV/CASY precedent, S2) has **re-escalated** on a name that had briefly de-escalated.
2. **LLY deferred a 4th consecutive session this reporting stretch (now 9 consecutive sessions total since Aug-7) and PWR deferred 3 consecutive sessions** — same Gate 6d/6e/Gate-4 family that has blocked every fresh-print qualifier since Jun-25 (S8). No new fill.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new backtests run this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S4, S5, S6, S7, S8, S9, M1–M5) | 0 formal | Procedural/monitoring/documentation rules, or a mechanism with no daily-bar-backtestable proxy (S8) |

No proposal newly crossed into STRONG-needing-a-backtest this cycle — see Notes below.

---

### ✅ Already Implemented

*(Unchanged: same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20%.)*

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e/Gate-4) vs. fresh-print PEAD entries.** Now flagged across **6 distinct `lessons.md` weeks** (Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17) and remains the dominant deployment blocker. LLY is now at **9 consecutive gate-defers** (Aug-7 through Aug-21) — the longest unbroken defer streak on a single name in the log — and PWR at 3. **Backtest still blocked by the same infrastructure gap** confirmed at the 2026-08-01 and 2026-08-15 reviews: Gate 6d/6e require Alpaca 5-minute intraday bars, and no intraday-capable script exists anywhere in `backtesting/scripts/` (directory listing this run shows no files newer than the 2026-08-15 review's read — confirmed via `git log --since=2026-08-15 -- backtesting/`, which returns only this routine's own prior commit). A daily-bar proxy remains methodologically unsound for the reasons noted in prior reviews — not attempted. **Recommend the human decide between:** (a) accept the gates as by-design chaotic-open protection, (b) add a partial/staggered entry for a repeatedly-deferred top pick (a fraction of target size on first Gate-6 defer, or a resting limit at/below prior close), or (c) commission an intraday-bar backtest script (needs Alpaca or another 5-min-bar source) before this gets real out-of-sample validation. Execution-layer (`market_open`) tuning decision, not a `strategy.md` change.
- **S2 — "Never-worked" chronic-underwater monitoring flag — RE-ESCALATED this run.** EME round-tripped from +0.34% (Aug-14, briefly de-escalated) back to −6.89% (Aug-21), hard-stop cushion now **1.19%** live (this review's Alpaca read). This is a market-beta drawdown (SPY −1.37% the same week), not a thesis break — correctly not cut per `strategy.md`'s midday rule. Evidence base unchanged and reinforced: GEV −$319.18, CASY −$813.58, `stop_audit_2026-07-07.md` (50% of all hard-stops chronic), and now EME is the third live instance of a position that briefly worked then round-tripped to a critical cushion. Verdict unchanged: recommend a `CHRONIC_WATCH` surface flag in `pre_market` (not auto-cut) — this would have given the human a decision point above the mechanical stop each of the last three times this pattern appeared.
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now recurring for **seven consecutive distinct weeks** (Jul-06, Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still reads *"Did any run breach sizing (**11%** cap per `strategy.md`)..."* against the authoritative **20%** in `memory/strategy.md`. Still a one-line text fix; still the cheapest unactioned item in the queue. No trading breach has resulted (no position has been sized between 11% and 20% that this discrepancy could misreport), but the audit-integrity risk persists every week it's open.
- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability.** **Held clean this cycle** — `computed_on: 2026-08-16` survived the full Aug-17→Aug-21 week without lapsing (expires 2026-08-23, i.e. tomorrow; the next test is whether the Aug-23 `universe_refresh` recomputes on schedule). This is the first full week without a regression since the fix first shipped Jul-19. **Not declaring this resolved** — it has been declared "resolved" twice before (Jul-25, and implicitly after Aug-16) and regressed both times on different root causes (git-transport, then Yahoo 429). No evidence found this run that `YF_DISABLE_CURL_CFFI=1` has been committed as a durable environment variable (grep of `routines/` for the flag returns nothing) — the recommendation from prior reviews stands: (i) make the fix durable in the routine environment rather than runtime-only, and (ii) add a loud Discord abort/re-flag in `universe_refresh` when `computed_on` fails to advance. Continues to gate S1 (see below).
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, tested 2026-06-30). `health_threshold_pct` confirmed still `0.0` in the current `pead_health.md` frontmatter this run — **still not applied**. No re-backtest (no new data since 2026-06-30). **Live-eligible this cycle** (pead_health.md is currently fresh), but per S7 above the human should not treat one clean week as proof the underlying compute path is durably fixed before applying this.
- **S4 — SEC EDGAR shelf-registration scan.** Unchanged (GOOGL −$413.92 precedent). No new instance this cycle.
- **S5 — Export-control (BIS) monitoring for semiconductor/IT positions.** Unchanged (AMD/NVDA precedent). No new instance this cycle (book remains Industrials-only via EME).
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks (May-11, Jun-17, Jun-26) — now **9 consecutive clean weeks running** (Jun-29 through Aug-21, all sessions ran on schedule per commit history and this week's `weekly_review` entry, which reports no scheduler gap). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; not implemented; no new instance.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 1/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance.
- **M5 — Between-seasons secondary entry lane** *(still 2 weeks: Jun-29, Jul-06)* — no new instance; this week's defers (LLY, PWR) were both primary-lane earnings-driven qualifiers, not a desert/secondary-lane situation.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. No high-ATR name has entered since (EME is a moderate-ATR Industrials name); nothing to re-flag this run.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 6 weeks; LLY now 9 consecutive defers, PWR 3 | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as-is, add partial/staggered override, or commission intraday backtest tooling |
| 2 | S2 | "Never-worked" chronic flag | 🔴 STRONG | 3 weeks + GEV −$319 + CASY −$814 + stop-audit; EME re-escalated to 1.19% cushion this cycle | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 3 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 7 consecutive weeks (Jul-06 → Aug-17) | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 4 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG | Held clean 1 full week (Aug-16→Aug-21) after 2 prior regressions; durability still unconfirmed | N/A — infra fix | Make `YF_DISABLE_CURL_CFFI=1`+`lxml` durable; add loud Discord abort/re-flag on stale `computed_on`; verify again at Aug-23 refresh |
| 5 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); live-eligible now that S7 is (tentatively) holding | Apply in `compute_pead_health.py` once S7's durability is confirmed |
| 6 | S4 | EDGAR shelf-registration scan | 🔴 STRONG | 4 weeks + $413.92 loss | Analytical — recommend | Add EDGAR scan to `pre_market` |
| 7 | S5 | Export-control monitoring | 🔴 STRONG | 4 weeks + AMD/NVDA stops | Analytical — recommend | Extend BIS scan to open positions |
| 8 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 9 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 9 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 10 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 11 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 12 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 13 | M5 | Between-seasons secondary entry lane | 🟡 MODERATE | 2 weeks | Not backtested | Wait for a concrete missed-candidate instance |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |

*(S8 holds #1 — still the single largest deployment blocker, streak extended to 9 sessions on LLY. S2 moves up to #2 on the EME re-escalation (was #5 at the 2026-08-15 review, de-escalated last cycle, now back up). S9 holds #3, one week closer to being the longest-unactioned cheap fix. S7 drops from #2 to #4 — the clean week is a positive signal but not yet trusted given 2 prior false-resolved calls. S1 holds #5, tentatively unblocked. S4/S5/S6 hold their relative order.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S4/S5/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap (confirmed no new scripts added to `backtesting/scripts/` since the 2026-08-15 review via `git log --since=2026-08-15 -- backtesting/`, which returns only this routine's own prior commit).
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = EME 13 @ $834.12 matches `memory/portfolio.md` exactly — 1/1 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** — content verified identical to the 2026-08-15 review's read (20% sizing cap, 8 concurrent, unchanged risk/entry/exit rules). The `git log` history for this file now points to a single commit dated 2026-08-07 rather than the previously-cited `dd2271d` — this is a repo-history artifact (the same recurring divergent-clone/force-update pattern documented throughout `portfolio.md`'s INFRA NOTEs across many prior routine runs), not a new human edit; content diff confirms no substantive change. No new proposal has been applied by the human this cycle.
- Proposals correctly implemented (unchanged, not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20%.

## 2026-08-29 — Weekly Strategy Review

**Run time:** Sat 2026-08-29 ~10:00 ET (market-independent — no clock gate needed for this routine; `GET /v2/clock` confirmed `is_open: false`, `next_open` 2026-08-31, as expected for a Saturday).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (0/8, last written by `market_close` 2026-08-28, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** **FRESH & NORMAL.** `computed_on: 2026-08-23`, `expires_on: 2026-08-30` (current). `realized_health_60d_pct: 2.284`, `health_sample_n: 91`, `health_threshold_pct: 0.0`, `health_ok: true`. This is the **second consecutive clean refresh cycle** (Aug-16 → Aug-23, no lapse) since the Aug-9 Yahoo-429 regression.
**SPY regime:** BULL — `pead_health.md`'s last computed reading (SPY $765.72 > 200MA $704.98) and the Aug-28 `market_close` log (SPY $769.28/$769.33) both confirm comfortably above the 200-day MA.
**`memory/strategy.md`:** unchanged. Content read fresh this run: 20% max position size, 8 max concurrent, 5/week base cap (2/week under ELEVATED_BAR or bear regime), −8% hard stop, partial-profit-lock at +10% (sell 1/3, trail remaining 2/3 at 7%), sector rules, regime gate — all identical to every prior review since the 2026-07-11 sizing-cap edit (`55e87ed`). No new human edit.
**New source material since the 2026-08-22 review:** one new `weekly_review` entry — "Week of 2026-08-24" (Mon Aug 24 → Fri Aug 28, commit `6defc3b`). Portfolio **−0.20%** vs SPY **+0.48%** (**−0.67 pts, underperformed**). Book went from 1/8 (EME) to FLAT (0/8) Monday and stayed flat all week. Key developments:
1. **EME's hard stop fired Aug 24 09:39 ET** (−8.66%, −$938.73, 19-day hold) — exactly the outcome the Aug-22 review flagged as likely (1.19% cushion). Thesis was intact at exit (pure market-beta drawdown, no company-specific catalyst). This completes EME's arc as a third real-money instance of the "never-worked / chronic-underwater" pattern (after GEV, CASY) — see S2 below.
2. **LLY was deferred a 10th consecutive session (Aug 24, Gate 6e) and then fell off the board** (dropped Aug 26 as a stale/decayed carryover, price below 21-EMA) — the single highest-conviction pick of the last month never once cleared the intraday execution gates and its catalyst simply expired unused. This is a 7th distinct `lessons.md` week for the execution-micro-gate pattern (S8).
3. **Wed–Fri (Aug 26/27/28) produced 0 candidates ≥6/10** — the first stretch this run-cycle where the *fundamental screen itself* ran dry (VEEV/ADSK/MRVL all sub-bar or negative-reaction), distinct from the "gates block qualifiers" mechanism. `lessons.md` frames this as candidate-supply decay as the Q2-2026 reporting cohort ages — the same underlying theme as the standing MODERATE proposal M5 (between-seasons secondary-lane usage), now flagged for a 3rd distinct week (Jun-29, Jul-06, Aug-24) — see M5 promotion below.
4. **Reading the live `routines/pre_market.md` this run surfaces a substantive positive finding not caught in any prior review**: Step 8h now contains a **SEC shelf-registration / dilution check (8h.i)** and a **BIS export-control check (8h.ii)** for every candidate, with an explicit "drop regardless of score" rule on a material flag. These are S4 and S5, live and enforced — see Already Implemented below.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new formal backtests this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S6, S7, S8, S9, M1–M4, M5-promoted) | 0 formal | Procedural/monitoring/documentation items, or a mechanism with no daily-bar-backtestable proxy (S8); M5 is a discretionary-lane usage recommendation, not a mechanical rule — no backtest attempted (see M5 below) |

No proposal newly crossed into "needs a fresh numeric backtest" this cycle. **S4 and S5 exit the backtest-eligibility question entirely this run — they are implemented, not proposals.**

---

### ✅ Already Implemented (additions since 2026-08-22 — moved out of ranking)

*(Items 1–6 — same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20% — remain implemented per prior entries; not repeated here.)*

7. **S4 RESOLVED — SEC EDGAR / shelf-registration dilution scan, confirmed live.** Direct read of `routines/pre_market.md` §8h.i this run: *"SEC shelf registration check: web_search `<TICKER> SEC S-3 shelf registration 2026` AND `<TICKER> equity offering dilution 2026`. If an active shelf registration (Form S-3) is found OR a recent equity offering announcement exists, flag as DILUTION RISK and drop the candidate."* This directly answers the proposal first flagged 2026-06-01 off the GOOGL −$413.92 precedent (4 distinct weeks: Jun-01, Jun-08, Jun-15, Jun-22) and confirmed unimplemented in every review through 2026-08-22. It is a mandatory step ("required for all candidates") with a hard drop rule, stronger than the original proposal's narrower ">5% of market cap" framing. **No prior review caught this landing** — `git log` on `routines/pre_market.md` is unreliable for dating it (the repo's recurring divergent-clone/history-rewrite artifact collapses its history to a single commit, `ccab1af`, dated Aug-14, which is almost certainly a repo-state snapshot rather than the true introduction commit), so the exact ship date cannot be pinned down from this routine's read-only vantage point — flagging that gap for the human, not treating it as a new finding this week specifically.
8. **S5 RESOLVED — BIS export-control scan for semiconductor/IT candidates, confirmed live.** Direct read of `routines/pre_market.md` §8h.ii this run: mandatory `BIS export control <TICKER> 2026` + `<TICKER> China export restriction 2026` searches for every IT-sector candidate (explicitly named: AMD, NVDA, MRVL, MU, AVGO, QCOM), with a hard "drop or heavily downrank" rule on a material 30-day-old BIS/entity-list/license action. This answers the proposal first flagged 2026-06-01 off the AMD/NVDA same-week BIS-driven stop-outs (4 distinct weeks: Jun-01, Jun-08, Jun-15, Jun-22). Same dating caveat as S4 above — the routine cannot pin down when this landed, only confirm it is live now.

Both S4 and S5 are removed from the ranked STRONG queue below — they are implemented controls now, not open recommendations. Recommend the human note this closes 2 of the longest-standing items in the log (originally flagged 2026-06-01, open for a symbolic ~13 weeks).

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e/Gate-4) vs. fresh-print PEAD entries.** Now flagged across **7 distinct `lessons.md` weeks** (Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17, Aug-24) and remains the dominant deployment blocker whenever the screen produces a qualifier. This week's instance is the cleanest illustration yet of the cost: LLY was deferred a 10th straight session and then simply **expired unfilled** as its catalyst aged out — the top-conviction idea of the last month produced zero P&L, positive or negative, purely because it never cleared the intraday gates. **Backtest still blocked by the same infrastructure gap** reconfirmed at every review since 2026-08-01: Gate 6d/6e require Alpaca 5-minute intraday bars; `backtesting/scripts/` still has no intraday-capable script (confirmed via directory listing this run — identical file list to the 2026-08-22 review, no new files). A daily-bar proxy remains methodologically unsound for the reasons noted in every prior review — not attempted. **Recommend the human decide between:** (a) accept the gates as by-design chaotic-open protection, (b) add a partial/staggered entry for a repeatedly-deferred top pick (a fraction of target size on first Gate-6 defer, or a resting limit at/below prior close), or (c) commission an intraday-bar backtest script (needs Alpaca or another 5-min-bar source) before this gets real out-of-sample validation. Execution-layer (`market_open`) tuning decision, not a `strategy.md` change.
- **S2 — "Never-worked" chronic-underwater monitoring flag — evidence reinforced with a third realized loss.** EME completed the exact GEV/CASY arc this week: entered on a strong beat (+25.31% EPS surprise), never sustainably green, round-tripped from a brief +0.34% back through cost to a critical cushion, and stopped out −8.66% (−$938.73) with thesis intact throughout. This is now **three independent real-money instances of the identical pattern** (GEV −$319.18 held 21d, CASY −$813.58 held 12d, EME −$938.73 held 19d) plus the `stop_audit_2026-07-07.md` finding that 50% of all hard-stops are chronic (≥10 days underwater before firing). The proposed flag would have given the human a visible decision point in each case, days before the mechanical stop fired. No formal backtest possible (monitoring/alerting rule, explicitly not an auto-cut, per its own design) — this remains an analytical-support verdict, unchanged in kind but strengthened in weight. **Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market`** (confirmed absent from the live routine text this run — no match for `CHRONIC_WATCH` anywhere in `routines/pre_market.md`).
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now recurring for **eight consecutive distinct weeks** (Jul-06 through Aug-24) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still reads *"Did any run breach sizing (**11%** cap per `strategy.md`)..."* against the authoritative **20%** in `memory/strategy.md`. Still a one-line text fix; still the cheapest unactioned item in the entire queue, and now has the longest unbroken flag streak of any unresolved proposal.
- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability — trending positive, durability still unconfirmed by design.** `pead_health.md` has now held clean through **two consecutive refresh cycles** (Aug-16→Aug-23, Aug-23→Aug-30 in progress) after two prior regressions (July git-transport bug, Aug-9 Yahoo 429). **New finding this run, not previously surfaced:** a repo-wide search for `YF_DISABLE_CURL_CFFI` (the documented fix) finds it **only inside memory/log prose** (`portfolio.md`, `research_log.md`, `lessons.md`, this log) — **zero occurrences in any committed script, config, or settings file.** The Aug-23 `universe_refresh` commit message claims *"fixed yfinance curl_cffi→requests proxy issue,"* but `compute_pead_health.py` itself contains no `requests.Session` injection, no `curl_cffi` handling, and no environment-variable read for this flag — the fix is, and apparently has only ever been, a runtime-only shell export made fresh each session. This means every clean week so far (Jul-19→Jul-24, then Aug-16→Aug-23) reflects a session that happened to set the variable, not a durable property of the codebase — exactly the failure mode that produced the Jul-26 regression the first time. Recommend the human treat the two-clean-week streak as **not evidence of a fix**, only as evidence the bug is intermittent by session, and prioritize committing the fix into `compute_pead_health.py` (or a checked-in environment/setup file this routine can find) rather than relying on it being re-exported correctly indefinitely. Continues to gate S1.
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, tested 2026-06-30). `health_threshold_pct` confirmed still `0.0` in the current `pead_health.md` frontmatter this run — **still not applied**. No re-backtest (no new data since 2026-06-30; Gate 3 spirit). Given the S7 finding immediately above, recommend the human not treat `pead_health.md`'s current freshness as a green light to apply S1 without also landing S7's durable fix — a threshold change is worthless the next time the recompute silently reverts to stale.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks (May-11, Jun-17, Jun-26) — now **10 consecutive clean weeks running** (Jun-29 through Aug-24, all sessions ran on schedule per commit history and this week's `weekly_review` entry). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible; this is now the longest clean streak of any item in the log.
- **M5 — Between-seasons / candidate-supply secondary entry lane — PROMOTED to STRONG this run (first time, 3rd distinct week reached).** First flagged 2026-06-29 (Q1/Q2 earnings desert, pre-season), carried 2026-07-06 (LEVI/PEP/DAL early-season misses), and now a third distinct instance 2026-08-24 — this time framed as **post-season decay** as the Q2-2026 reporting cohort ages out (0 candidates ≥6/10 for 3 straight sessions, the first purely-empty-screen stretch distinct from the Gate-6 blocking pattern). Same underlying proposal both times: lean more actively on the already-threshold-exempt analyst-revision/partnership-catalyst secondary lane to reduce multi-session 100%-cash stretches between and around earnings seasons, rather than loosening the primary EPS/score bar. **Why STRONG now:** meets the explicit 3-distinct-weeks bar (Step 3) for the first time. **No formal backtest attempted** — this is a discretionary sourcing/cadence recommendation, not a parameterized mechanical rule, so there is nothing to run through the backtest engine; treated procedurally like S6/S8/S9. **Existing indirect backtest evidence continues to support the *shape* of this fix over the alternative**: `memory/backtest_risk_sweep_2026-07-08.md` (cited in the 2026-07-11 review) found that loosening the *primary*-lane entry filters overfits badly (MaxDD −6%→−27/−48%, consecutive losses 5→14-22 on the same OOS window) — independent evidence that widening the secondary lane, not lowering the primary bar, is the more defensible lever if the human wants to address the recurring cash-drag pattern. **Still no single documented instance of a specific missed secondary-lane candidate that would have qualified and won** — the evidence is 3 weeks of pattern + indirect backtest support, not a quantified opportunity-cost number. Recommend the human weigh: (a) formalize secondary-lane sourcing as an explicit daily step in `pre_market` rather than an implicit exemption, or (b) accept the seasonal cash-drag as correct discipline (no signal = no trade) and take no action.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed not implemented this run (no `stop_order_id`/orphan-scan logic found in `routines/market_open.md`).
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 0/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance (EME's stop fired intraday at 09:39 ET, not after-hours — not a relevant instance either way).
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance (no sizing corrections this cycle — book was flat all week).

*(M5 moves up to the STRONG section this run — see above.)*

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. EME (moderate-ATR Industrials) is the only name that has traded since; nothing to re-flag this run.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 7 weeks; LLY 10 defers then expired unfilled | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as-is, add partial/staggered override, or commission intraday backtest tooling |
| 2 | S2 | "Never-worked" chronic flag | 🔴 STRONG | GEV −$319, CASY −$814, **EME −$939 (NEW, 3rd instance)** + stop-audit (50% chronic) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 3 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 8 consecutive weeks (Jul-06 → Aug-24) | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 4 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG | 2 clean cycles, but **NEW: zero durable fix found anywhere in the repo** — still a session-only env var | N/A — infra fix | Commit the fix into code/config, not a per-session export; do not credit the 2-week streak as durability |
| 5 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); blocked pending S7 being a *real* fix, not a lucky streak | Apply in `compute_pead_health.py` only once S7 is durably committed |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 10 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 7 | M5 | Between-seasons / candidate-supply secondary lane | 🔴 STRONG (promoted, new) | 3 distinct weeks (Jun-29, Jul-06, Aug-24) + indirect backtest support (Jul-08 sweep) | Not backtestable (discretionary sourcing rule) | Formalize secondary-lane sourcing in `pre_market`, or accept as by-design discipline |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |
| ✅ | S4 | EDGAR shelf-registration scan | **IMPLEMENTED (confirmed live this run)** | — | — | Closed — no further action |
| ✅ | S5 | Export-control (BIS) monitoring | **IMPLEMENTED (confirmed live this run)** | — | — | Closed — no further action |

*(S4/S5 exit the ranked queue entirely this run — confirmed implemented. S8/S2/S9/S7/S1/S6 hold their relative order from 2026-08-22 with evidence updates as noted. **M5 enters the STRONG queue for the first time at #7**, having crossed the 3-distinct-week bar.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap (confirmed no new scripts added to `backtesting/scripts/` since the 2026-08-15 review — directory listing identical); M5 is a discretionary sourcing-cadence recommendation with no mechanical parameter to test.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = `[]` matches `memory/portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** — content read fresh this run and compared against the 2026-08-22 review's cited values; identical (20% sizing cap, 8 concurrent, unchanged risk/entry/exit rules). No new human edit this cycle.
- **Two of the longest-standing proposals close out this run**: S4 (EDGAR shelf-registration scan, first flagged 2026-06-01) and S5 (BIS export-control monitoring, first flagged 2026-06-01) are both confirmed live in `routines/pre_market.md` §8h. Neither this routine nor any prior `strategy_review` entry had caught this — flagging for the human that the routine's own audit trail missed a live implementation for at least several weekly cycles; the recommendation is unchanged (nothing further to do), but the miss itself is worth noting as a process gap in this routine's own diligence.
- **S7 finding this run materially changes its risk read**: two clean weeks looked like durability, but a repo-wide search finds the fix exists nowhere except memory/log prose — it has never been committed to `compute_pead_health.py` or any config file. The clean streak is luck-of-the-session, not a fix. This downgrades confidence that S1 can be safely applied even though `pead_health.md` is currently fresh.
- Proposals correctly implemented (unchanged, not re-recommended): same-day cap, macro deferral, partial profit-lock, mandatory pead_health refresh verification, opening-range entry filter, max position size 20%, plus (confirmed live this run) SEC EDGAR shelf-registration scan and BIS export-control monitoring.

---

## 2026-09-05 — Weekly Strategy Review

**Run time:** Sat 2026-09-05 ~10:00 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (0/8, last written by `market_close` 2026-09-04, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** **STALE / EXPIRED, confirmed by direct read this run.** `computed_on: 2026-08-23`, `expires_on: 2026-08-30` — 6 days past expiry as of this run. This is a direct, first-hand confirmation of the regression `lessons.md`'s Aug-31-week entry flagged: the Aug-30 `universe_refresh` rebuilt `universe.md` but did **not** recompute `pead_health.md` for a **third** time (after the July git-transport bug and the Aug-9 Yahoo-429 miss). `posture: NORMAL` (last known reading, realized_health_60d 2.284%, health_ok true) is being carried forward read-only by `pre_market` per its fail-safe design — no trading impact, but the signal-health control has now failed to persist on 3 of the last ~9 weekly refresh cycles. See S7 below.
**SPY regime:** BULL — `pead_health.md`'s last computed reading (SPY $765.72 > 200MA $704.98) and the Sep-4 `market_close` log (SPY $770.18/$769.96) both confirm comfortably above the 200-day MA.
**`memory/strategy.md`:** unchanged. Content read fresh this run: 20% max position size, 8 max concurrent, 5/week base cap (2/week under `ELEVATED_BAR` or bear regime), −8% hard stop, partial-profit-lock at +10% (sell 1/3, trail remaining 2/3 at 7%), sector rules, regime gate — all identical to every prior review since the 2026-07-11 sizing-cap edit. No new human edit. **Per this routine's own rule, no edit was made to this file.**
**New source material since the 2026-08-29 review:** one new `weekly_review` entry — "Week of 2026-08-31" (Mon Aug 31 → Fri Sep 4, commit `903e8f4`). Portfolio **0.00%** vs SPY **+0.12%** (**−0.12 pts, marginally underperformed**). Book stayed FLAT (0/8, 100% cash) the entire week — the second consecutive fully-flat week since the EME stop-out (Aug 24). Key developments:
1. **CRM deferred Mon Aug 31 (Gate 6e, no breakout confirm) and DELL deferred Thu Sep 3 (Gate 6d, chaotic open)** — both cleared the fundamental screen (CRM catalyst-exempt guidance raise, DELL +44.26% EPS surprise) but neither filled. This is an **8th distinct `lessons.md` week** for the execution-micro-gate pattern (S8): Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17, Aug-24, **Aug-31 (new)**.
2. **Tue Sep 1 and Wed Sep 2 produced 0 candidates ≥6/10** — another purely-empty-screen stretch, the same candidate-supply-decay mechanism first flagged Jun-29 and Jul-06, then Aug-24, and now **Aug-31 (4th distinct week)** — promotes no further (already STRONG) but reinforces M5.
3. **PEAD-health persist regression, 3rd instance — see pead_health.md status above and S7 below.** `lessons.md` explicitly flags this as "the same fault seen Jul 19→26 and Aug 2→9," now recurring a third time at the Aug-30 refresh.
4. No new fills, no new closed trades, no new sizing decisions — S2 (chronic-underwater flag), S1 (ELEVATED_BAR threshold), M1–M4, S3-V1/V2, W1 all have **no new evidence this cycle** (book was flat all week).

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new formal backtests this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted; no new data since 2026-06-30, so no re-test this run (Gate 3 spirit — nothing to gain from re-running the identical periods) |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S6, S7, S8, S9, M1–M4, M5) | 0 formal | Procedural/monitoring/documentation items, or a mechanism with no daily-bar-backtestable proxy (S8); M5 is a discretionary-lane usage recommendation, not a mechanical rule — no backtest attempted |

No proposal newly crossed into "needs a fresh numeric backtest" this cycle, and no proposal above its backtest-count limit was re-tested. **`backtesting/scripts/` directory listing is identical to every review since 2026-07-25/08-15/08-22/08-29** — no new intraday-bar-capable script exists, so S8 remains analytically blocked, not re-attempted with an unsound daily-bar proxy.

---

### ✅ Already Implemented (unchanged this run — confirms the loop is closing)

*(Items 1–8 — same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, max position size 20%, opening-range entry filter [Gate 6], SEC EDGAR/shelf-registration dilution scan [S4, `routines/pre_market.md` §8h.i], BIS export-control scan [S5, §8h.ii] — all reconfirmed live this run via direct file reads. No new items implemented since 2026-08-22.)*

---

### 🔴 STRONG Proposals

- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability — ESCALATED, 3rd regression now CONFIRMED (not just risked).** Last review (2026-08-29) found the documented `YF_DISABLE_CURL_CFFI` fix exists only in memory/log prose, never committed to `compute_pead_health.py` or any config, and warned that the "two clean cycles" streak was luck-of-the-session, not durability — recommending the human "not treat the two-clean-week streak as evidence of a fix." **That warning played out immediately**: this run's direct read of `pead_health.md` confirms `computed_on: 2026-08-23` / `expires_on: 2026-08-30`, i.e. the very next refresh cycle (Aug-30) again failed to recompute it, exactly like the July and Aug-9 failures. Re-confirmed via repo search this run: **zero occurrences of `YF_DISABLE_CURL_CFFI` or `curl_cffi` handling in `compute_pead_health.py`** — still nothing committed. This is now **3 confirmed regressions** of the same root cause (July git-transport, Aug-9 Yahoo-429, Aug-30 silent miss) against roughly 9 weekly refresh cycles — a >30% failure rate on a control that's supposed to gate risk-posture decisions. No formal backtest possible (infra reliability issue, not a mechanical rule). **Escalated to rank #2 this run** (from #4) given the fix is now proven to not exist in committed code, and the control is *currently* offline as this review runs. **Recommend the human commit the transport fix directly into `compute_pead_health.py` (or a checked-in `.env`/setup script this routine's tooling sources) — not a per-session shell export — before crediting any future clean streak as resolved.**
- **S8 — Execution micro-gates (Gate 6d/6e/Gate-4) vs. fresh-print PEAD entries.** Now flagged across **8 distinct `lessons.md` weeks** (Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17, Aug-24, **Aug-31 new**). This week's instances (CRM Gate 6e, DELL Gate 6d) are two more genuine fundamental qualifiers — one an EPS-exempt guidance-raise/partnership catalyst, one a +44.26% EPS surprise — that cleared the screen and still didn't fill. **Backtest still blocked by the same infrastructure gap** reconfirmed again this run: Gate 6d/6e require Alpaca 5-minute intraday bars; no intraday-capable script exists in `backtesting/scripts/` (directory listing unchanged since 2026-07-25). A daily-bar proxy remains methodologically unsound. **Recommend the human decide between:** (a) accept the gates as by-design chaotic-open protection, (b) add a partial/staggered entry for a repeatedly-deferred top pick, or (c) commission an intraday-bar backtest script before this gets real out-of-sample validation. Execution-layer (`market_open`) tuning decision, not a `strategy.md` change.
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged this run — no new instance (book flat all week, no position to go chronic). Evidence stands at three independent real-money instances (GEV −$319.18, CASY −$813.58, EME −$938.73) plus the `stop_audit_2026-07-07.md` finding that 50% of hard-stops are chronic (≥10 days underwater before firing). No formal backtest possible (monitoring/alerting rule, not an auto-cut, by its own design). Confirmed still absent this run: no `CHRONIC_WATCH` match anywhere in `routines/pre_market.md`. **Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market`.**
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now recurring for **nine consecutive distinct weeks** (Jul-06 through Aug-31) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still reads *"Did any run breach sizing (**11%** cap per `strategy.md`)..."* against the authoritative **20%** in `memory/strategy.md`. Still a one-line text fix; still the cheapest unactioned item in the entire queue.
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, tested 2026-06-30). `health_threshold_pct` last confirmed `0.0` — **still not applied**. No re-backtest (no new data since 2026-06-30). Given S7's confirmed 3rd regression this run, the recommendation is **strengthened, not weakened**: do not apply this threshold change until S7's fix is durably committed to code — a threshold on a control that silently reverts to stale roughly a third of the time is not a safe change to make yet.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks (May-11, Jun-17, Jun-26) — now **11 consecutive clean weeks running** (Jun-29 through Aug-31, all sessions ran on schedule this cycle too). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible — longest clean streak of any item in the log.
- **M5 — Between-seasons / candidate-supply secondary entry lane.** Reinforced this run with a **4th distinct week** (Jun-29, Jul-06, Aug-24, **Aug-31 new** — Tue/Wed Sep 1–2 zero-candidate days). Same underlying proposal: lean more actively on the already-threshold-exempt analyst-revision/partnership-catalyst secondary lane to reduce multi-session 100%-cash stretches between/around earnings seasons, rather than loosening the primary EPS/score bar. No formal backtest attempted — discretionary sourcing/cadence recommendation, not a parameterized mechanical rule. Indirect backtest support unchanged (`memory/backtest_risk_sweep_2026-07-08.md`: loosening the *primary*-lane filters overfits badly — MaxDD −6%→−27/−48%, consecutive losses 5→14-22 OOS). No single documented instance yet of a specific missed secondary-lane candidate that would have qualified and won.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed not implemented this run (no `stop_order_id`/orphan-scan logic found in `routines/market_open.md`).
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 0/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance this week (book flat, no stop activity).
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance (no sizing decisions this cycle — book flat all week).

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. No high-ATR name has entered since; nothing to re-flag this run.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 8 weeks; CRM+DELL (NEW) both cleared screen, neither filled | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as-is, add partial/staggered override, or commission intraday backtest tooling |
| 2 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG (escalated) | **3rd regression CONFIRMED this run** (July git-transport, Aug-9 Yahoo-429, Aug-30 silent miss); fix still absent from all committed code | N/A — infra fix | Commit the fix into code/config now, not a per-session export; control is live-broken as of this run |
| 3 | S2 | "Never-worked" chronic flag | 🔴 STRONG | GEV −$319, CASY −$814, EME −$939 (no new instance this week) + stop-audit (50% chronic) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 4 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 9 consecutive weeks (Jul-06 → Aug-31) | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 5 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); blocked pending S7 being a *real* fix | Apply in `compute_pead_health.py` only once S7 is durably committed |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 11 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 7 | M5 | Between-seasons / candidate-supply secondary lane | 🔴 STRONG | 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31) + indirect backtest support (Jul-08 sweep) | Not backtestable (discretionary sourcing rule) | Formalize secondary-lane sourcing in `pre_market`, or accept as by-design discipline |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |
| ✅ | S4 | EDGAR shelf-registration scan | **IMPLEMENTED** | — | — | Closed — no further action |
| ✅ | S5 | Export-control (BIS) monitoring | **IMPLEMENTED** | — | — | Closed — no further action |

*(S7 moves up to #2 this run — from #4 — on the strength of the confirmed 3rd regression; it now gates S1's application and is a currently-live control failure, not a suspected one. S8/S2/S9/S1/S6/M5 hold their relative order from 2026-08-29 with evidence updates as noted.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap; M5 is a discretionary sourcing-cadence recommendation with no mechanical parameter to test.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = `[]` matches `memory/portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** — content read fresh this run and compared against the 2026-08-29 review's cited values; identical. No new human edit this cycle, and none was made by this routine.
- **Headline of this run: S7's "durability risk" flagged last week is no longer hypothetical.** The 2026-08-29 review explicitly warned not to credit the then-current 2-clean-cycle streak as a real fix, because the documented remedy exists only in prose, never in code. This run's direct read of `pead_health.md` (still stuck at `computed_on: 2026-08-23`, now 6+ days expired) confirms that warning was correct within one cycle. This is the strongest, most actionable finding of the week and is why S7 is escalated to rank #2.
- **SPY buy-and-hold benchmark reminder (Step 4d, N/A this run):** no proposal was backtested this cycle, so there is no new "improves but still underperforms SPY" case to flag. Standing context: the book has been ~90–100% cash for most of the last 10 weeks while SPY has generally trended up — the strategy's live YTD performance vs. SPY buy-and-hold remains the responsibility of `weekly_review`'s own tracking, not restated here.

## 2026-09-12 — Weekly Strategy Review

**Run time:** Sat 2026-09-12 ~10:00 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]` MATCHES `memory/portfolio.md` FLAT book (0/8, last written by `market_close` 2026-09-11, itself 0/0 PASS) → **0/0 PASS, zero divergence.**
**pead_health.md status:** FRESH — `computed_on: 2026-09-06`, `expires_on: 2026-09-13` (still current as of this run). `posture: NORMAL`, `realized_health_60d_pct: 0.03` (n=186, threshold 0.0) — this is a **second consecutive clean refresh cycle** after the confirmed 3rd regression at 2026-08-30 (see S7 below). One additional clean cycle is not yet grounds to close S7.
**SPY regime:** BULL — SPY $770.19 (per `pead_health.md` snapshot) / $764.14 (2026-09-11 close per `market_close` log), both comfortably above 200MA ($709.87).
**`memory/strategy.md`:** unchanged. Content read fresh this run: 20% max position size, 8 max concurrent, 5/week base cap (2/week under `ELEVATED_BAR` or bear regime), −8% hard stop, partial-profit-lock at +10% (sell 1/3, trail remaining 2/3 at 7%), sector rules, regime gate — identical to every prior review since the 2026-07-11 sizing-cap edit. No new human edit. **Per this routine's own rule, no edit was made to this file.**
**New source material since the 2026-09-05 review:** one new `weekly_review` entry — "Week of 2026-09-07" (Tue Sep 8 → Fri Sep 11, 4-session week, commit `c0cec3b`). Portfolio **0.00%** vs SPY **−0.78%** (**+0.78 pts, outperformed** — pure beta-reduction from a 100%-cash book in a down week, not alpha). Book stayed FLAT (0/8, 100% cash) — the **third consecutive fully-flat week** since the EME stop-out (Aug 24). Key developments:
1. **DELL deferred 4 more times this week (5 consecutive sessions counting Sep 3)** on Gate 6d/6e execution micro-gates, despite clearing Gates 1–5 with a genuine +43.7% EPS surprise every session. This is a **9th distinct `lessons.md` week** for the execution-micro-gate pattern (S8): Jul-13, Jul-20, Jul-27, Aug-03, Aug-10, Aug-17, Aug-24, Aug-31, **Sep-07 (new)**. Unlike prior weeks, `lessons.md` explicitly notes this week's flatness was driven by **gate-throughput, not candidate supply** (a real, strong, repeatable candidate existed every session) — a materially different failure mode than the Aug-31/Aug-24 candidate-supply-decay instances credited to M5. This week's evidence is therefore counted toward **S8 only**, not M5.
2. **PEAD-health persist regression did NOT recur** at the Sep-6 refresh (see pead_health.md status above) — second clean cycle, feeding S7's tracking but not closing it (fix still absent from committed code — reconfirmed this run: zero occurrences of `YF_DISABLE_CURL_CFFI`/`curl_cffi` in `compute_pead_health.py`).
3. **New item — `portfolio.md` file-size bloat.** `lessons.md` flags for the first time (as a "Proposed rule changes" entry) that `memory/portfolio.md` has grown to ~302KB of accumulated audit comments and now exceeds this routine's own single-read limit. First distinct week flagged → tiers MODERATE (see M6 below).
4. `routines/weekly_review.md` line 32 still reads **11%** against the authoritative **20%** in `memory/strategy.md` — confirmed unfixed this run via direct read (S9, now a **10th consecutive distinct week**: Jul-06 through Sep-07).
5. No new fills, no new closed trades, no new sizing decisions — S1, S2, S6, S3-V1/V2, M1–M4 have **no new evidence this cycle** (book was flat all week).

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new formal backtests this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted; no new data since 2026-06-30, so no re-test this run (Gate 3 spirit — nothing to gain from re-running the identical periods) |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S6, S7, S8, S9, M1–M6) | 0 formal | Procedural/monitoring/documentation items, or a mechanism with no daily-bar-backtestable proxy (S8); M5 is a discretionary-lane usage recommendation and M6 a housekeeping item, not parameterized mechanical rules — no backtest attempted |

No proposal newly crossed into "needs a fresh numeric backtest" this cycle, and no proposal above its backtest-count limit was re-tested. `backtesting/scripts/` directory listing is unchanged since 2026-07-25 — no new intraday-bar-capable script exists, so S8 remains analytically blocked, not re-attempted with an unsound daily-bar proxy.

---

### ✅ Already Implemented (unchanged this run — confirms the loop is closing)

*(Items 1–8 — same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, max position size 20%, opening-range entry filter [Gate 6], SEC EDGAR/shelf-registration dilution scan [S4, `routines/pre_market.md` §8h.i], BIS export-control scan [S5, §8h.ii] — all reconfirmed live this run via direct file reads. No new items implemented since 2026-08-22.)*

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e) vs. fresh-print PEAD entries.** Now flagged across **9 distinct `lessons.md` weeks** (Jul-13 through Aug-31, **Sep-07 new**). This week's instance (DELL, +43.7% EPS surprise, cleared Gates 1–5 every session, deferred 5 consecutive sessions on 6d/6e) is the cleanest single-name test case yet: candidate supply was explicitly NOT the constraint this week, isolating gate-throughput as the sole cause of the flat book. `lessons.md` refines the proposed remedy: a **partial/staggered entry that sizes DOWN into a repeated defer** (not an override that disables the guard) — the Sep-10 −5.33% reversal in DELL is cited as evidence the guards are sometimes correctly protective, so any fix must not simply bypass them. Backtest remains blocked by the same infrastructure gap reconfirmed again this run: Gate 6d/6e require Alpaca 5-minute intraday bars; no intraday-capable script exists in `backtesting/scripts/` (directory listing unchanged since 2026-07-25). A daily-bar proxy remains methodologically unsound. **Recommend the human decide between:** (a) accept the gates as by-design chaotic-open protection, (b) add a partial/staggered, size-down entry for a repeatedly-deferred top pick, or (c) commission an intraday-bar backtest script before this gets real out-of-sample validation.
- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability.** Unchanged verdict — **now 2 consecutive clean refresh cycles** (Aug-30 3rd regression → Sep-06 clean → this run confirms still FRESH, expires 2026-09-13). Reconfirmed this run: **zero occurrences of `YF_DISABLE_CURL_CFFI` or `curl_cffi` handling in `compute_pead_health.py`** — the documented fix still exists only in memory/log prose, never in committed code. Per the routine's own established caution (validated by the actual 3rd regression after two prior "looks fixed" streaks), **two clean cycles is not evidence of a durable fix.** No formal backtest possible (infra reliability issue, not a mechanical rule). **Recommend the human commit the transport fix directly into `compute_pead_health.py` (or a checked-in setup script) — not a per-session shell export — and add a loud Discord alert if `computed_on` fails to advance on schedule — before crediting any clean streak as resolved.**
- **S2 — "Never-worked" chronic-underwater monitoring flag.** Unchanged this run — no new instance (book flat all week, no position to go chronic). Evidence stands at three independent real-money instances (GEV −$319.18, CASY −$813.58, EME −$938.73) plus the `stop_audit_2026-07-07.md` finding that 50% of hard-stops are chronic. No formal backtest possible (monitoring/alerting rule by its own design). Confirmed still absent this run: no `CHRONIC_WATCH` match anywhere in `routines/pre_market.md`. **Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market`.**
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now recurring for **ten consecutive distinct weeks** (Jul-06 through Sep-07) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still reads *"Did any run breach sizing (**11%** cap per `strategy.md`)..."* against the authoritative **20%** in `memory/strategy.md`. Still a one-line text fix; still the cheapest unactioned item in the entire queue.
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, tested 2026-06-30). `health_threshold_pct` last confirmed `0.0` — **still not applied**. No re-backtest (no new data since 2026-06-30). S7 gating this application is unchanged — still recommend holding until S7's fix is durably committed to code, not just a clean streak.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks — now **12 consecutive clean weeks running** (Jun-29 through Sep-07, all sessions ran on schedule this cycle too). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible.
- **M5 — Between-seasons / candidate-supply secondary entry lane.** No new instance this cycle — the Sep-07 week's flatness is attributed to S8 (gate-throughput), not candidate supply, per `lessons.md`'s own explicit distinction (see item 1 above). Evidence remains at 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31). No formal backtest attempted — discretionary sourcing/cadence recommendation, not a parameterized mechanical rule. Indirect backtest support unchanged (`memory/backtest_risk_sweep_2026-07-08.md`: loosening the *primary*-lane filters overfits badly — MaxDD −6%→−27/−48%, consecutive losses 5→14-22 OOS).

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed not implemented this run (no `stop_order_id`/orphan-scan logic found in `routines/market_open.md`).
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 0/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance this week (book flat, no stop activity).
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance (no sizing decisions this cycle — book flat all week).
- **M6 — `portfolio.md` archive/rotation (NEW).** First distinct week flagged (Sep-07): the file has grown to ~302KB of accumulated audit-comment history and now exceeds this routine's own single-read limit, per `lessons.md`. Sound reasoning, no contradicting evidence, but only one week of evidence and not itself a trading-rule change — tiers MODERATE. What would promote it: a second distinct week flagged, or a routine run actually failing/erroring because it couldn't read the file (vs. merely exceeding a soft limit). Not a `strategy.md` matter — an operational housekeeping recommendation (trim/rotate embedded audit history to a dated archive file) for the human or for `market_close`'s own file-writing logic.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. No high-ATR name has entered since; nothing to re-flag this run.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 9 weeks; DELL (NEW) isolates gate-throughput as sole cause, 5 consecutive defers | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as-is, add partial/staggered size-down override, or commission intraday backtest tooling |
| 2 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG | 2 consecutive clean cycles post-3rd-regression; fix still absent from all committed code | N/A — infra fix | Commit the fix into code/config now; 2 clean cycles ≠ resolved (per own established caution) |
| 3 | S2 | "Never-worked" chronic flag | 🔴 STRONG | GEV −$319, CASY −$814, EME −$939 (no new instance this week) + stop-audit (50% chronic) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 4 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 10 consecutive weeks (Jul-06 → Sep-07) | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 5 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); blocked pending S7 being a *real* fix | Apply in `compute_pead_health.py` only once S7 is durably committed |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 12 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 7 | M5 | Between-seasons / candidate-supply secondary lane | 🔴 STRONG | 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31); no new instance this week (this week's flatness attributed to S8, not M5) | Not backtestable (discretionary sourcing rule) | Formalize secondary-lane sourcing in `pre_market`, or accept as by-design discipline |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 12 | M6 | `portfolio.md` archive/rotation (NEW) | 🟡 MODERATE | 1 week (Sep-07) | Not backtestable (housekeeping) | Trim/rotate embedded audit history to a dated archive file |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |
| ✅ | S4 | EDGAR shelf-registration scan | **IMPLEMENTED** | — | — | Closed — no further action |
| ✅ | S5 | Export-control (BIS) monitoring | **IMPLEMENTED** | — | — | Closed — no further action |

*(Rank order unchanged from 2026-09-05 — no proposal was promoted or demoted this cycle. M6 is a new addition at the bottom of the MODERATE tier.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap; M5/M6 are discretionary/housekeeping recommendations with no mechanical parameter to test.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = `[]` matches `memory/portfolio.md`'s FLAT book — 0/0 PASS, zero divergence (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** — content read fresh this run and compared against the 2026-09-05 review's cited values; identical. No new human edit this cycle, and none was made by this routine.
- **Headline of this run: S8 got its cleanest test case yet.** DELL cleared every fundamental gate (Gates 1–5) with a genuine +43.7% EPS surprise and was still deferred 5 consecutive sessions purely on intraday execution micro-gates, in a week `lessons.md` itself confirms had no candidate-supply problem. This isolates gate-throughput, not candidate scarcity, as this week's binding constraint on deployment — sharpening the case for a human decision on S8's three options.
- **SPY buy-and-hold benchmark reminder (Step 4d, N/A this run):** no proposal was backtested this cycle, so there is no new "improves but still underperforms SPY" case to flag. Standing context: the book has been ~90–100% cash for most of the last 11 weeks while SPY has generally trended up — the strategy's live YTD performance vs. SPY buy-and-hold remains the responsibility of `weekly_review`'s own tracking, not restated here.


---

## 2026-09-19 — Weekly Strategy Review

**Run time:** Sat 2026-09-19 ~10:12 ET (market-independent — clock confirms `is_open=false`, next_open 2026-09-21; no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[DELL 19 @ $577.93 avg]` MATCHES `memory/portfolio.md` (1/8, ~88.8% cash). Sole open order = `-8%` hard stop `3837d86d` (sell 19 @ $531.70 GTC, status=new/working) MATCHES, no orphans (`/v2/orders?status=open` returns exactly this one order) → **1/1 PASS, zero divergence.** This is the first non-flat reconciliation this routine has seen in several cycles (book was 0/0 flat every review from 2026-08-29 through 2026-09-12).
**pead_health.md status:** STILL STALE — `computed_on: 2026-09-06`, `expires_on: 2026-09-13` (now 6 days expired). The 2026-09-13 Sunday refresh failed to advance it a 4th time (see S7 below); the next scheduled `universe_refresh` is 2026-09-20 (tomorrow), so this is expected to either resolve or regress again at that run — outside this routine's window to re-check.
**SPY regime:** BULL — last known reading (pead_health.md snapshot, 2026-09-06): SPY $770.19 vs 200MA $709.87. `lessons.md`'s Week-of-2026-09-14 entry confirms BULL persisted through Sep-18 (SPY $761.62 close, still well above the ~$710 200MA). No regime-gate live effect this cycle beyond what `pre_market`/`market_open` already applied.
**`memory/strategy.md`:** unchanged. Content read fresh this run: 20% max position size, 8 max concurrent, 5/week base cap (2/week under `ELEVATED_BAR` or bear regime), −8% hard stop, partial-profit-lock at +10% (sell 1/3, trail remaining 2/3 at 7%), sector rules, regime gate — identical to every prior review since the 2026-07-11 sizing-cap edit. No new human edit. **Per this routine's own rule, no edit was made to this file.**
**New source material since the 2026-09-12 review:** one new `weekly_review` entry — "Week of 2026-09-14" (Mon Sep 14 → Fri Sep 18, full 5-session week, commit `03c9d42`). Portfolio **−0.12%** vs SPY **−0.33%** (**+0.21 pts, outperformed** on the matched basis; the Mon→Fri-only basis inverts to −0.23 pts due to a mid-week SPY dip-and-recover — both cited in `lessons.md`, neither restated as this routine's own metric). Key developments:
1. **DELL finally filled (Wed Sep 17), ending the 3-week fully-flat streak.** 19 sh @ $577.93 (~11.3% of entry equity), −8% hard stop `3837d86d` at $531.70 placed same session, currently −1.07% unrealized. This came after **8 consecutive Gate 6d/6e defers** (Sep 3 → Sep 16) — a **10th distinct `lessons.md` week** for the S8 execution-micro-gate pattern (Jul-13 → Sep-14, no gap). `lessons.md` frames the eventual clean fill as *validating* the gates' design (they also correctly kept the book out of the Sep-10 −5.33% reversal), and narrows the still-open question to specifically the **partial/staggered, size-down entry variant** for a repeatedly-deferred top pick — not a proposal to loosen or disable Gate 6d/6e. This is the first real-money data point on S8's cost side (an ~2-week drift-capture latency on a genuine +43% surprise), counted as new evidence but not a reason to re-tier or backtest (still structurally blocked by the intraday-bar infra gap).
2. **PEAD-health persist regression recurred a 4th time (Sep 13).** Same fault as Jul 19→26, Aug 2→9, Aug 30 — `pead_health.md` stuck at `computed_on 2026-09-06` while `universe.md` advanced normally. This directly confirms the 2026-08-29 review's warning that "two clean cycles is not evidence of a durable fix" (the Sep-6 cycle was clean, this is the very next cycle regressing). S7's escalation from prior reviews stands; this is treated as reconfirming evidence, not new evidence requiring a rank change.
3. **S9 sizing-cap doc discrepancy is "no longer hypothetical."** DELL's 11.3% entry sits directly on the disputed seam: clean under `strategy.md`'s authoritative 20% cap, but marginally over the stale **11%** figure `routines/weekly_review.md` line 32 still cites — confirmed still unfixed this run via direct read. **11th consecutive distinct week** (Jul-06 → Sep-14). This is the first live entry to actually test the seam since the discrepancy was first flagged; evidence strength is unchanged (still a one-line doc bug, not a `strategy.md` matter) but urgency is higher because a real trade now sits inside the disputed range.
4. **M6 (`portfolio.md` bloat) reaches a 2nd distinct week** (Sep-07, Sep-14; file now ~324KB). Per Step 3 tiering rules, one more distinct week (or an actual read-failure, not just exceeding a soft limit) is needed to promote MODERATE → STRONG — this run keeps it MODERATE.
5. No new evidence this cycle for S1, S2, S6, M1–M4 (S2's chronic-underwater precedent did not apply — DELL is 1 day old at review time, not chronic).

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new formal backtests this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted; no new data since 2026-06-30, so no re-test this run (Gate 3 spirit — nothing to gain from re-running the identical periods) |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | Do not re-test on the 2022–2024/2025/2026 periods without a materially new dataset or a walk-forward design |
| All others (S2, S6, S7, S8, S9, M1–M6) | 0 formal | Procedural/monitoring/documentation items, or a mechanism with no daily-bar-backtestable proxy (S8); M5 is a discretionary-lane usage recommendation and M6 a housekeeping item, not parameterized mechanical rules — no backtest attempted |

DELL's Sep-17 fill is new real-money evidence for S8 but does not change its backtestability: Gate 6d/6e require intraday (5-minute) bars, and `backtesting/scripts/` still has no intraday-capable script (directory listing unchanged since 2026-07-25) — confirmed again this run. No proposal newly crossed into "needs a fresh numeric backtest" this cycle, and no EXHAUSTED proposal was re-tested.

---

### ✅ Already Implemented (unchanged this run — confirms the loop is closing)

*(Items 1–8 — same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, max position size 20%, opening-range entry filter [Gate 6], SEC EDGAR/shelf-registration dilution scan [S4, `routines/pre_market.md` §8h.i], BIS export-control scan [S5, §8h.ii] — all reconfirmed live this run via direct file reads. No new items implemented since 2026-08-22.)*

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e) vs. fresh-print PEAD entries.** Now flagged across **10 distinct `lessons.md` weeks** (Jul-13 through Sep-14, no gap). This week's development is a genuine outcome, not just another defer: after 8 consecutive sessions of Gate 6d/6e deferring DELL (+43.7% surprise), the position filled cleanly the moment the open was orderly and the breakout confirmed (Sep 17) — validating the gates' design rather than exposing a flaw. The remaining open question is narrower than before: not "are the gates too strict" but specifically whether a **partial/staggered, size-down entry** on a repeatedly-deferred top pick is worth adding, given the ~2-week drift-capture latency this instance cost. Backtest remains structurally blocked: Gate 6d/6e require Alpaca 5-minute intraday bars; no intraday-capable script exists in `backtesting/scripts/` (confirmed unchanged again this run). **Recommend the human decide between:** (a) accept the gates as-is now that a clean real-money validation exists, (b) add a partial/staggered size-down override specifically for repeatedly-deferred (5+ session) high-conviction names, or (c) commission an intraday-bar backtest script before further tuning.
- **S7 — `compute_pead_health.py` / `universe_refresh` recompute reliability.** Escalated language reconfirmed: the 2026-09-13 refresh is a **4th confirmed regression** (Jul 19→26, Aug 2→9, Aug 30, **Sep 13 new**), arriving the cycle immediately after the "2 consecutive clean cycles" streak the 2026-09-12 review explicitly warned not to credit as a fix. Reconfirmed this run: **zero occurrences of `YF_DISABLE_CURL_CFFI`/`curl_cffi` handling anywhere in committed code** — the fix still lives only in memory/log prose. No formal backtest possible (infra reliability issue). **Recommend the human commit the transport fix directly into `compute_pead_health.py` (or a checked-in setup script) now — not a per-session shell export — and add the loud Discord abort/re-flag on `computed_on` failing to advance, which prior reviews have repeatedly recommended and which would have caught this exact regression the same day instead of a week later.**
- **S2 — "Never-worked" chronic-underwater monitoring flag.** No new instance this run (DELL is 1 day old at review time — too young to be chronic). Evidence stands unchanged: three independent real-money instances (GEV −$319.18, CASY −$813.58, EME −$938.73) plus the `stop_audit_2026-07-07.md` finding that 50% of hard-stops are chronic. Confirmed still absent this run: no `CHRONIC_WATCH` match anywhere in `routines/pre_market.md`. Directly relevant again now that a live position (DELL) exists to eventually apply it to. **Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market`.**
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now recurring for **eleven consecutive distinct weeks** (Jul-06 through Sep-14) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still reads the stale **11%** figure against the authoritative **20%** in `memory/strategy.md`. **This week is qualitatively different: DELL's 11.3% entry is the first live trade to actually land inside the disputed 11%–20% seam**, so the discrepancy is no longer a hypothetical doc-hygiene issue — it directly affects how this week's own rule-adherence audit reads (clean under 20%, a nominal "breach" under the stale 11% text). Still the cheapest unactioned item in the entire queue; still a one-line text fix, still not a `strategy.md` matter this routine can apply itself.
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%: 52 trades, 2.0% avg, PF 1.62; IS 2022–2024 quality improves 1.89% vs 1.77%, tested 2026-06-30). `health_threshold_pct` last confirmed `0.0` — **still not applied**. No re-backtest (no new data since 2026-06-30). Still recommend holding until S7's fix is durably committed to code — this week's 4th S7 regression is itself further reason not to trust a threshold change layered on top of an unreliable recompute path.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks — now **13 consecutive clean weeks running** (Jun-29 through Sep-14). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible; lowest urgency of the STRONG-tier items.
- **M5 — Between-seasons / candidate-supply secondary entry lane.** No new instance this cycle (this week's single fill was a primary-lane PEAD entry, not a secondary-lane catalyst pick). Evidence remains at 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31). No formal backtest attempted — discretionary sourcing/cadence recommendation. Indirect backtest support unchanged (`backtest_risk_sweep_2026-07-08.md`: loosening the *primary*-lane filters overfits badly — MaxDD −6%→−27/−48%, consecutive losses 5→14-22 OOS).

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed not implemented this run. Note: DELL's stop WAS placed same-session at fill (no orphan window this time), but that is normal-path behavior, not evidence the orphan-queue safeguard exists.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; `strategy.md` still caps at 8; moot this cycle at 1/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; no new instance this week (DELL's stop is GTC and has not fired).
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance (DELL's sizing was calculated correctly in a single pass, no correction needed).
- **M6 — `portfolio.md` archive/rotation.** Now **2 distinct weeks** (Sep-07, Sep-14; file ~324KB, growing). Sound reasoning, no contradicting evidence, but per Step 3 rules needs a 3rd distinct week (or an actual read-failure, not just exceeding a soft limit) to promote to STRONG. Not a `strategy.md` matter — an operational housekeeping recommendation for the human or for `market_close`'s own file-writing logic.

---

### ⚪ WEAK / EXHAUSTED

- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). Do not re-test without a materially new dataset. `lessons.md` continues to carry this item forward in its "still pending" boilerplate list (again this week, as "volatility-scaled stop width for high-ATR names") without noting it's exhausted — same hygiene gap flagged 2026-08-01; DELL is not a high-ATR name this cycle, so nothing new to evaluate regardless.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 10 weeks; DELL filled cleanly Sep-17 after 8 defers — first real-money validation | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as validated, add partial/staggered size-down override, or commission intraday backtest tooling |
| 2 | S7 | Harden `compute_pead_health.py` / `universe_refresh` recompute | 🔴 STRONG | **4th confirmed regression (Sep-13)** — recurred the cycle right after 2 "clean" cycles | N/A — infra fix | Commit the fix into code/config now, not a per-session export; add loud Discord alert on stall |
| 3 | S2 | "Never-worked" chronic flag | 🔴 STRONG | GEV −$319, CASY −$814, EME −$939 (no new instance this week) + stop-audit (50% chronic) | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 4 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 11 consecutive weeks (Jul-06 → Sep-14); DELL's 11.3% entry now sits directly on the disputed seam | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 5 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); blocked pending S7 being a *real* fix | Apply in `compute_pead_health.py` only once S7 is durably committed |
| 6 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 13 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 7 | M5 | Between-seasons / candidate-supply secondary lane | 🔴 STRONG | 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31); no new instance this week | Not backtestable (discretionary sourcing rule) | Formalize secondary-lane sourcing in `pre_market`, or accept as by-design discipline |
| 8 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 9 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 10 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 11 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| 12 | M6 | `portfolio.md` archive/rotation | 🟡 MODERATE | 2 weeks (Sep-07, Sep-14) | Not backtestable (housekeeping) | Trim/rotate embedded audit history to a dated archive file; needs 1 more week (or a read-failure) to promote |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only |
| ✅ | S4 | EDGAR shelf-registration scan | **IMPLEMENTED** | — | — | Closed — no further action |
| ✅ | S5 | Export-control (BIS) monitoring | **IMPLEMENTED** | — | — | Closed — no further action |

*(Rank order unchanged from 2026-09-12 — no proposal was promoted or demoted this cycle; M6 advances within the MODERATE tier from 1 to 2 weeks but is not yet at the promotion bar.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 is EXHAUSTED; S2/S6/S7/S9 are procedural/operational/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap (confirmed unchanged again this run — no new script in `backtesting/scripts/`); M5/M6 are discretionary/housekeeping recommendations with no mechanical parameter to test.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = `[DELL 19 @ $577.93]` matches `memory/portfolio.md` — **1/1 PASS, zero divergence** (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch). This is the first non-empty book this routine has reconciled against since 2026-08-22.
- **`memory/strategy.md` unchanged** — content read fresh this run and compared against the 2026-09-12 review's cited values; identical. No new human edit this cycle, and none was made by this routine.
- **Headline of this run: DELL's fill turns S8 from a pure opportunity-cost argument into a real trade-off with a real number attached.** Eight consecutive Gate 6d/6e defers, then a clean entry on the first orderly/confirmed open — this is the clearest evidence yet that the gates work as designed, while also being the first concrete measurement of their latency cost (~2 weeks on a +43% surprise). Combined with S7's 4th regression landing the very next cycle after looking "fixed," and S9's doc discrepancy now sitting under a live position instead of a hypothetical, this review's queue has three of its top four STRONG items freshly reinforced by direct, current evidence rather than carried-forward boilerplate — the human decisions on S8, S7, and S9 are now higher-value to make than in prior cycles.
- **SPY buy-and-hold benchmark reminder (Step 4d, N/A this run):** no proposal was backtested this cycle, so there is no new "improves but still underperforms SPY" case to flag. Standing context: the book has been ~89–100% cash for most of the last 12 weeks while SPY has generally trended up; this week's single ~11%-sized DELL position is the first step toward real deployment. Live YTD performance vs. SPY buy-and-hold remains `weekly_review`'s own tracking responsibility, not restated here.

---

## 2026-09-26 — Weekly Strategy Review

**Run time:** Sat 2026-09-26 ~10:00 ET (market-independent — no clock gate needed for this routine).
**Routine:** `strategy_review`.
**Reconciliation (read-only sanity check):** `GET /v2/positions` = `[]`, `GET /v2/orders?status=open` = `[]` MATCHES `memory/portfolio.md` FLAT book (0/8, last written by `market_close` 2026-09-25 — "BOOK: FLAT (0/8, 100% cash)... DELL 19 @ $577.93 exited 2026-09-24 10:52 ET via −8% hard stop") → **0/0 PASS, zero divergence.** Account ACTIVE, trading_blocked=false, equity $96,448.31, cash $96,448.31 (100%).
**pead_health.md status:** FRESH — `computed_on: 2026-09-20`, `expires_on: 2026-09-27`. `posture: ELEVATED_BAR`, `realized_health_60d_pct: -0.337` (n=370, threshold 0.0, health_ok=false). The Sep-20 refresh advanced cleanly (2nd clean cycle in a row after the Sep-13 regression — see S7 below; still not grounds to close S7).
**universe.md status:** FRESH — `screened_on: 2026-09-20`, `expires_on: 2026-09-27`, 244 passed / 1291 rejected.
**SPY regime:** BULL — SPY $771.35 (2026-09-25 close) vs 200MA ~$712.48 — comfortably above.
**`memory/strategy.md`:** unchanged. Content read fresh this run: 20% max position size, 8 max concurrent, 5/week base cap (2/week under `ELEVATED_BAR` or bear regime), −8% hard stop, partial-profit-lock at +10% (sell 1/3, trail remaining 2/3 at 7%), sector rules, regime gate — identical to every prior review since the 2026-07-11 sizing-cap edit. No new human edit. **Per this routine's own rule, no edit was made to this file.**
**New source material since the 2026-09-19 review:** one new `weekly_review` entry — "Week of 2026-09-21" (Mon Sep 21 → Fri Sep 25, full 5-session week). Portfolio **−0.71%** vs SPY **+1.28%** (**−1.99 pts, first underperformance in several reviews**). Key developments:
1. **DELL's −8% hard stop fired Sep 24 (−$879.70 / −8.01%, held 7 days), thesis intact at exit.** The stop was mechanical and correct per rules, but `lessons.md` now promotes "volatility-scaled stop width" (an ATR-scaled stop, e.g. `max(−8%, k×ATR(14))`) to its **top recommendation**, citing DELL as the cleanest evidence yet (an intact-thesis +43% PEAD winner clipped by ordinary volatility in a high-ATR name). **This is the same underlying proposal as S3-V2 ("ATR stop, wider/uncapped variant"), which is already EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent parameter-sweep reproduction, both concluding the wider/ATR-scaled stop fails out-of-sample and increases MaxDD/consecutive-loss counts). Per Gate 3, this MUST NOT be re-backtested a third time on the 2022–2024/2025/2026 periods — DELL is one new real-money data point, not a new backtest dataset or out-of-sample year, so it does not license a re-test. **This is the same lessons.md hygiene gap flagged 2026-08-01 and 2026-09-19: the routine keeps re-surfacing an EXHAUSTED proposal under fresh framing ("volatility-scaled stop width," now elevated to "top recommendation") without acknowledging it was already tested twice and rejected.** Counted as reconfirming evidence for the EXHAUSTED status, not a new proposal or a reason to re-test.
2. **PEAD posture flipped to ELEVATED_BAR (realized_health −0.337%, n=370)** — first flip since the health metric went live; overlay working as designed (FRESH, correctly raising the bar). Monitoring only, no proposal.
3. **New proposal (1st week): "always-on core/quality sleeve to offset cash drag."** `lessons.md` asks whether a small always-on index/quality sleeve should offset the opportunity cost of being 100% cash in a rising tape, since this week the cash posture was a drag (realized the DELL loss, then missed SPY's +1.28% bounce) rather than a benefit. **Tiered WEAK, not MODERATE**, despite sound immediate reasoning: it is contradicted by the log's own accumulated evidence — the Sep-07 and Sep-14 reviews (and others) explicitly credit the same 100%-cash posture as a *favorable* beta-reducer in down weeks, and it would introduce a standing position type (an always-on index/quality holding) outside the strategy's current fundamentals-based, signal-driven design. One data point cutting the opposite direction from several prior data points is not sound-and-uncontradicted evidence; flagging it for the human's awareness only.
4. **`memory/portfolio.md` bloat (M6) reaches a 3rd distinct week** (Sep-07, Sep-14, Sep-21) — confirmed on disk at **348KB** this run (`du -h memory/portfolio.md`), exceeding single-read limits (this routine had to page it). Per Step 3 tiering rule ("one more distinct week... to promote MODERATE → STRONG"), **M6 is promoted to STRONG this run.**
5. **S9 (sizing-cap doc discrepancy, 11% vs 20%) reaches a 12th consecutive distinct week** (Jul-06 → Sep-21, no gap) — confirmed still unfixed this run via direct read: `routines/weekly_review.md` line 32 still cites the stale **11%** figure against the authoritative **20%** in `memory/strategy.md`. No new live entry this week to test the seam (book stayed flat after the DELL exit), but the discrepancy itself is unchanged and remains the cheapest unactioned item in the queue.
6. **S8 (execution micro-gates) reaches an 11th consecutive distinct week** (Jul-13 → Sep-21, no gap) — `lessons.md` again lists "the partial/staggered-entry lever for repeatedly-deferred high-conviction names (DELL 8-session-defer precedent)" in its carry-forward list. No new development this week (DELL's stop-out is S3/ATR-stop evidence, not new gate-throughput evidence); count incremented for the repeated mention only.
7. **Correction to S7's tracked scope — a hygiene finding, not new evidence.** Direct read of `routines/universe_refresh.md` this run (lines 83–98) shows the **"loud Discord alert on `pead_health.md` stall" is already implemented**: the routine has a mandatory post-condition check ("VERIFY the refresh actually happened... If `computed_on != today`... Add a `⚠️ PEAD health NOT refreshed (stale since <computed_on>)` line to the Discord message") and `git log -S` shows this text has been present since the file's earliest tracked history — i.e., it predates every prior `strategy_review` run, including the 2026-06-30 through 2026-09-19 reviews that repeatedly recommended adding it. **Those prior reviews never actually re-read `routines/universe_refresh.md` to verify this ask; they carried the recommendation forward as boilerplate.** Reclassifying: the Discord-alert half of S7 moves to ✅ Already Implemented (below). Only the transport-level fix remains open — confirmed this run via direct read of `compute_pead_health.py`: no `YF_DISABLE_CURL_CFFI`/`curl_cffi` handling anywhere in the committed script (only generic `except Exception` blocks and a retry-on-insufficient-data loop for SPY bars, nothing earnings-data-source-specific). S7 is narrowed accordingly.
8. No new evidence this cycle for S1, S2, S6, M1–M4.

---

### Anti-overfitting counters (Gate 3) — carried forward, unchanged (no new formal backtests this cycle)

| Proposal | Times backtested (formal) | Status |
|----------|---------------------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not yet applied by human) | Not exhausted; no new data since 2026-06-30, so no re-test this run |
| S3 — ATR stop, TIGHTER/capped variant (V1) | 1 (2026-06-25) — REJECTED | Not exhausted, but no new evidence to justify a re-test |
| S3 — ATR stop, WIDER/uncapped variant (V2) | 2 (2026-07-04 formal + 2026-07-08 independent sweep reproduction) — **EXHAUSTED** | DELL's Sep-24 stop-out is new real-money evidence but NOT a new backtest dataset — do not re-test V2 on the 2022–2024/2025/2026 periods without a materially new out-of-sample year or a walk-forward design. This is the second consecutive review to note `lessons.md` re-surfacing this EXHAUSTED item as if new (2026-09-19, now 2026-09-26). |
| All others (S2, S6, S7, S8, S9, M1–M6) | 0 formal | Procedural/monitoring/documentation items, or a mechanism with no daily-bar-backtestable proxy (S8); no intraday-bar backtest script exists in `backtesting/scripts/` (confirmed unchanged again this run) |

No proposal newly crossed into "needs a fresh numeric backtest" this cycle, and no EXHAUSTED proposal was re-tested.

---

### ✅ Already Implemented (updated this run)

*(Items 1–8 — same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, max position size 20%, opening-range entry filter [Gate 6], SEC EDGAR/shelf-registration dilution scan [S4, `routines/pre_market.md` §8h.i], BIS export-control scan [S5, §8h.ii] — all reconfirmed live this run via direct file reads.)*

9. **NEW this run — S7's "loud Discord alert on `pead_health.md` stall" half.** Confirmed implemented in `routines/universe_refresh.md` (post-condition verification + `⚠️ PEAD health NOT refreshed` Discord line) — present since before the earliest reviews in this log; prior reviews (2026-06-30 through 2026-09-19) never verified this directly and kept recommending it as outstanding. Only S7's transport-level fix (retry/backoff or `YF_DISABLE_CURL_CFFI` handling committed into `compute_pead_health.py`) remains open — see S7 below.

*Note (recurring hygiene item, unchanged): `lessons.md`'s "still pending from prior weeks" boilerplate continues to list the SEC EDGAR shelf-registration scan (S4) and BIS export-control monitoring (S5) as pending even though both are confirmed implemented in `routines/pre_market.md`. Flagged again this run — same gap noted in multiple prior reviews.*

---

### 🔴 STRONG Proposals

- **S8 — Execution micro-gates (Gate 6d/6e) vs. fresh-print PEAD entries.** Now **11 consecutive distinct weeks** (Jul-13 → Sep-21). No new development this week — DELL's exit is S3/ATR-stop evidence, not gate-throughput evidence. Standing recommendation unchanged: human decides between (a) accept the gates as validated by the Sep-17 clean DELL fill, (b) add a partial/staggered size-down override for repeatedly-deferred (5+ session) high-conviction names, or (c) commission an intraday-bar backtest script (still does not exist).
- **S9 — Reconcile the `routines/weekly_review.md` sizing-cap text (11% → 20%).** Now **12 consecutive distinct weeks** (Jul-06 → Sep-21) — confirmed still unfixed via direct read this run. Cheapest unactioned item in the entire queue (one-line text fix); not a `strategy.md` matter this routine can apply itself.
- **M6 — `memory/portfolio.md` archive/rotation.** **PROMOTED to STRONG this run** — 3rd distinct week flagged (Sep-07, Sep-14, Sep-21), file confirmed at 348KB on disk this run, exceeding single-read limits and repeatedly flagged by `market_close`. Not a `strategy.md` matter — recommend the human sign off on trimming/archiving the embedded audit-comment history to a dated archive file (mirroring the existing `trade_log.md`/`research_log.md` rotation pattern), since deleting audit history needs human approval.
- **S7 — `compute_pead_health.py` transport-reliability fix (narrowed scope this run).** The Discord-alert half is now confirmed already implemented (see above) and moved out of this item. What remains: **4 confirmed silent-regression cycles** (Jul 19→26, Aug 2→9, Aug 30, Sep 13) where `pead_health.md` failed to advance despite `universe.md` advancing normally in the same run — confirmed again this run: zero `YF_DISABLE_CURL_CFFI`/`curl_cffi`-specific handling anywhere in the committed `compute_pead_health.py`. The existing Discord alert now catches each regression the same day (an improvement over "a week later," now confirmed to already exist), but the underlying data-path fragility itself is still unfixed. **Recommend the human commit a retry/backoff or alternate-source fallback directly into `compute_pead_health.py` (not a per-session shell export) so the alert stops firing at all.**
- **S2 — "Never-worked" chronic-underwater monitoring flag.** No new instance this run (book has been flat since the Sep-24 DELL exit — nothing chronic to flag). Evidence unchanged: three independent real-money instances (GEV −$319.18, CASY −$813.58, EME −$938.73) plus the `stop_audit_2026-07-07.md` finding that 50% of hard-stops are chronic. Confirmed still absent this run: no `CHRONIC_WATCH` match anywhere in `routines/pre_market.md`. **Verdict unchanged: recommend implementing a `CHRONIC_WATCH` surface flag in `pre_market`.**
- **S1 — ELEVATED_BAR realized-health threshold −1.0%.** Unchanged: ✅ BACKTEST SUPPORTS (OOS 2025–2026 identical at 0% vs −1.0%; tested 2026-06-30). `health_threshold_pct` confirmed still `0.0` this run — not applied. No re-backtest (no new data). Still recommend holding until S7's transport fix is durably committed — a threshold change layered on an unreliable recompute path is not worth applying yet, and the posture just flipped to ELEVATED_BAR this week on the current threshold, making the recompute path's reliability more consequential, not less.
- **S6 — Missed `pre_market` scheduler-gap investigation.** Unchanged, originally flagged 3 weeks — now **14 consecutive clean weeks running** (Jun-29 → Sep-21). Root cause still never formally investigated, but live recurrence risk continues to trend toward negligible; lowest urgency of the STRONG-tier items.
- **M5 — Between-seasons / candidate-supply secondary entry lane.** No new instance this cycle (the one closed trade this week was a primary-lane PEAD stop-out, not a secondary-lane sourcing gap). Evidence remains at 4 distinct weeks (Jun-29, Jul-06, Aug-24, Aug-31). No formal backtest attempted — discretionary sourcing/cadence recommendation.

---

### 🟡 MODERATE Proposals (ranked, not backtested)

- **M1 — Orphan stop queue in `market_open`** *(still 2 weeks: May-11, May-18)* — unchanged; confirmed not implemented this run. DELL's Sep-17 stop was placed same-session (no orphan window), consistent with normal-path behavior rather than evidence the safeguard exists.
- **M2 — Max concurrent positions 8→10** *(still 1 week: May-26)* — unchanged; moot this cycle at 0/8 deployed.
- **M3 — GTC stop behavior on paper account** *(still 1 week: Jun-01)* — unchanged; DELL's Sep-24 stop fired during regular market hours (10:52 ET), so no new after-hours-fill instance this cycle.
- **M4 — Sizing-correction process clarification** *(still 1 week: Jun-01)* — unchanged; no new instance.

---

### ⚪ WEAK / EXHAUSTED

- **W0 — "Always-on core/quality sleeve to offset cash drag" (NEW this run, 1 week: Sep-21).** Sound immediate reasoning (this week's cash posture was a drag, not a benefit) but contradicted by the log's own multi-week evidence that the same posture has repeatedly been a favorable beta-reducer; would also introduce a standing position type outside the strategy's current signal-driven design. Flagged for human awareness only — not ranked as MODERATE pending more weeks of evidence in either direction.
- **W1 — Trailing-stop pre-alert at +8% unrealized** — unchanged, superseded by the live partial profit-lock rule.
- **S3-V1 — ATR stop, tighter/capped variant** — REJECTED (2026-06-25); 1 rejection, not re-tested.
- **S3-V2 — ATR stop, wider/uncapped variant** — **EXHAUSTED** (2 rejections: 2026-07-04 formal + 2026-07-08 independent reproduction). `lessons.md` re-surfaced this again this week (as "volatility-scaled stop width," promoted to "top recommendation," citing DELL) without noting it's the same exhausted proposal — 2nd consecutive review flagging this hygiene gap (2026-09-19, now 2026-09-26). Do not re-test without a materially new dataset or walk-forward design; human/manual review only.

---

### Ranked summary table

| Rank | ID | Proposal | Tier | Evidence | Backtest verdict | Recommended action |
|------|----|----------|------|----------|------------------|--------------------|
| 1 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG | 11 weeks (Jul-13 → Sep-21) | Blocked — needs intraday-bar backtest infra (still does not exist) | Human decision: accept as validated, add partial/staggered size-down override, or commission intraday backtest tooling |
| 2 | S9 | Fix `weekly_review.md` sizing-cap text (11%→20%) | 🔴 STRONG | 12 consecutive weeks (Jul-06 → Sep-21) | N/A — one-line doc fix | Human edits `routines/weekly_review.md` line 32: 11% → 20% |
| 3 | M6 | `portfolio.md` archive/rotation | 🔴 **STRONG (promoted this run)** | 3 distinct weeks (Sep-07, Sep-14, Sep-21); confirmed 348KB on disk | Not backtestable (housekeeping) | Human sign-off to trim/archive embedded audit history to a dated file |
| 4 | S7 | Harden `compute_pead_health.py` transport reliability (narrowed) | 🔴 STRONG | 4th confirmed silent-regression cycle (Sep-13); Discord alert now confirmed already implemented | N/A — infra fix | Commit retry/backoff or fallback-source fix into `compute_pead_health.py` code itself |
| 5 | S2 | "Never-worked" chronic flag | 🔴 STRONG | GEV −$319, CASY −$814, EME −$939 + stop-audit (50% chronic); no new instance this week | Analytical — recommend | Add `CHRONIC_WATCH` alert to `pre_market` |
| 6 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG | 3 weeks + data | ✅ OOS-supported (2026-06-30); blocked pending S7's transport fix | Apply in `compute_pead_health.py` only once S7 is durably committed |
| 7 | S6 | Missed scheduler investigation | 🔴 STRONG | 3 weeks originally; now 14 consecutive clean weeks | Operational | Investigate trigger config to confirm root cause; recurrence risk now very low |
| 8 | M5 | Between-seasons / candidate-supply secondary lane | 🔴 STRONG | 4 distinct weeks; no new instance this week | Not backtestable (discretionary sourcing rule) | Formalize secondary-lane sourcing in `pre_market`, or accept as by-design discipline |
| 9 | M1 | Orphan stop queue | 🟡 MODERATE | 2 weeks | Not backtested | Consider adding to `market_open` |
| 10 | M2 | Max concurrent 8→10 | 🟡 MODERATE | 1 week | Not backtested | Wait for more evidence |
| 11 | M3 | GTC stop behavior | 🟡 MODERATE | 1 week | Not backtested | Monitor; investigate paper-acct behavior |
| 12 | M4 | Sizing-correction process | 🟡 MODERATE | 1 week | Not backtested | Low priority — add to `market_open` checklist |
| — | W0 | Always-on core/quality sleeve | ⚪ WEAK (new) | 1 week, contradicted by prior weeks' evidence | Not backtestable (discretionary) | Awareness only — do not act pending more evidence |
| — | W1 | Trailing-stop pre-alert | ⚪ WEAK | 1 week | Superseded | No action |
| — | S3-V1 | ATR stop, tighter/capped | ⚪ Rejected | 1 rejection | Rejected 2026-06-25 | No re-test |
| — | S3-V2 | ATR stop, wider/uncapped (a.k.a. "volatility-scaled stop width") | ⚪ **EXHAUSTED** | 2 rejections | Rejected 2026-07-04 + confirmed 2026-07-08 | Do not re-test — human/manual review only; DELL's Sep-24 stop-out does not change this |
| ✅ | S4 | EDGAR shelf-registration scan | **IMPLEMENTED** | — | — | Closed — no further action |
| ✅ | S5 | Export-control (BIS) monitoring | **IMPLEMENTED** | — | — | Closed — no further action |
| ✅ | S7b | PEAD-health stall Discord alert | **IMPLEMENTED (reclassified this run)** | — | — | Closed — confirmed already present in `routines/universe_refresh.md`, predates this log |

*(M6 promotes from MODERATE to STRONG this run. S7 is narrowed in scope after its Discord-alert half was confirmed already implemented. All other rank positions unchanged from 2026-09-19.)*

---

### Notes on this run

- **No formal numeric backtest was run this session** — consistent with every review since 2026-06-30. S1 has a standing OOS-supported result with no new data to re-test against; S3-V2 remains EXHAUSTED and was correctly NOT re-tested despite `lessons.md` re-surfacing it under new framing; S2/S6/S9 are procedural/monitoring/documentation items with no mechanical rule to backtest; S8 remains blocked by the intraday-data infrastructure gap (confirmed unchanged again this run); M5/M6 are discretionary/housekeeping recommendations with no mechanical parameter to test.
- **`backtesting/data_cache/` remains empty** (per `.gitignore`); no fetch was needed this run.
- **Reconciliation:** `GET /v2/positions` = `[]`, `/v2/orders?status=open` = `[]` — matches `memory/portfolio.md` FLAT book exactly. **0/0 PASS, zero divergence** (read-only sanity check per Gate 2; this routine does not own reconciliation and would not abort even on a mismatch).
- **`memory/strategy.md` unchanged** — content read fresh this run and compared against the 2026-09-19 review's cited values; identical. No new human edit this cycle, and none was made by this routine.
- **Headline of this run: two accuracy corrections outweigh the week's few genuinely new data points.** (1) S7's Discord-alert ask was already implemented all along — this log's own prior reviews (2026-06-30 onward) carried it forward as outstanding without re-verifying `routines/universe_refresh.md` directly; narrowing S7 to just the transport fix is a more honest and more actionable ask going forward. (2) `lessons.md`'s "volatility-scaled stop width" framing of the DELL stop-out is the same EXHAUSTED S3-V2 proposal wearing new evidence, not a new STRONG candidate — Gate 3 correctly blocks a third backtest on the same periods, and this review recommends the human treat any further DELL-style stop-outs as expected variance under an already-tested-and-rejected stop design, not fresh grounds to revisit it, unless a genuinely new out-of-sample dataset becomes available. Substantively, M6 (portfolio.md bloat) crossing its 3rd-week promotion threshold is the one new actionable STRONG item this cycle.

---

## 2026-10-03 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-09-28 (the only new entry since the 2026-09-26 review). `memory/strategy.md` read fresh and unchanged. Read-only reconciliation: Alpaca `/v2/positions` = `[]` vs `portfolio.md` FLAT → 0/0 PASS.*

### What's new this cycle
- Week of 2026-09-28 was a 100%-cash, zero-trade week (0 fills). Nothing new on the stop/exit side, so no new evidence for S2/S3/S7-data.
- One new item: **KMX (CarMax, +59.7% EPS surprise)** is on the watchlist `pending_review`. It is a human-gated watchlist adjudication, not a rule proposal.
- The cash-drag / always-on sleeve question (W0) is now flagged a **2nd distinct week** (Sep-21, Sep-28) and is escalated.
- `lessons.md` again re-lists the "volatility-scaled stop width" item (S3-V2, EXHAUSTED) as a standing carry-forward.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted; no new data, not re-tested |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED**; the item was re-surfaced in lessons.md again (3rd consecutive review). Not re-tested. |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** No proposal newly qualified as STRONG and backtestable, and no EXHAUSTED item was re-tested. `backtesting/data_cache/` is empty.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap, opening-range entry filter (Gate 6), S4 EDGAR shelf-registration scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert. These are unchanged from the 2026-09-26 review.
*Hygiene: lessons.md's "standing carry-forwards" still list the S4 and S5 scans and a "LOUD Discord re-flag" (S7b) as pending, though all three are implemented. This has been flagged repeatedly.*

### 🔴 STRONG
- **S9 — `routines/weekly_review.md` line 32 says 11%, but `strategy.md` says 20%.** Flagged in 13 consecutive weeks. Re-verified unfixed this run. Human applies this; this routine does not. **Fix:** change `11%` → `20%` on line 32.
- **M6 — `portfolio.md` rotation.** The file is 375,708 bytes, up from 348KB at the last review, and exceeds single-read limits. Recommend archiving the embedded audit comments to a dated file under `memory/archive/`. Deleting audit history needs human sign-off.
- **S8 — Execution micro-gates vs fresh-print entries.** Flagged in 12 weeks. Blocked: there is no intraday-bar backtest script. The human decides whether to accept the gates, add a staggered size-down override, or commission intraday tooling.
- **S7 — `compute_pead_health.py` transport reliability.** Still no retry or `curl_cffi` handling in the script. The overlay stayed fresh this cycle (computed 2026-09-27, expires 2026-10-04), so there was no new regression. The Discord alert already exists. Recommend committing retry/backoff in code.
- **S2 — `CHRONIC_WATCH` flag.** `grep -c CHRONIC_WATCH routines/pre_market.md` = 0. No new instance (flat book). Verdict unchanged: recommend implementing.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30). `health_threshold_pct` is still `0.0`. Realized health is −0.32% (n=394), so the posture is ELEVATED_BAR. Recommendation unchanged: hold until S7 is durably fixed. Note that the −1.0% threshold would have placed the current −0.32% reading in NORMAL posture; weigh that against the 21-session candidate drought before deciding.
- **S6 — Scheduler-gap investigation.** 15 consecutive clean weeks. Lowest urgency.
- **M5 — Between-seasons candidate-supply lane.** 4 weeks. This week's drought (about 21 sessions with 0 in-universe qualifiers) adds supportive context but is not a new distinct-week flag. Not backtestable.

### 🟡 MODERATE (not backtested)
- **W0 → M7 — Cash-drag / always-on core sleeve.** *Promoted from WEAK: now 2 distinct weeks (Sep-21, Sep-28).* Evidence is mixed. The book was flat for two weeks and SPY was about flat on the matched basis (−0.22%). The earlier weeks showed cash as a beta-reducer. It would also add a position type outside the signal-driven design. To promote to STRONG it needs a 3rd week, or a manual request for a SPY-sleeve backtest (SPY is directly testable). The human decides.
- **M1** Orphan stop queue (2 weeks): unchanged.
- **M2** Max concurrent 8→10 (1 week): moot at 0/8.
- **M3** GTC stop behavior (1 week): unchanged.
- **M4** Sizing-correction process (1 week): unchanged.
- **K1 — KMX watchlist adjudication (human action, not a rule).** +59.7% EPS surprise clears the >20% bar but KMX is not in the universe cache. Setting it `active` is human-only.

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped ("volatility-scaled stop width"): **EXHAUSTED**. Re-surfaced for the 3rd consecutive review. Do not re-test without a materially new out-of-sample year or a walk-forward design.

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | S9 | Fix weekly_review.md sizing text 11%→20% | 🔴 STRONG (13 wks) | Human one-line edit |
| 2 | M6 | portfolio.md archive/rotation (375KB) | 🔴 STRONG | Human sign-off to archive |
| 3 | S8 | Execution micro-gates vs fresh-print entries | 🔴 STRONG (12 wks) | Human decision (accept / staggered / commission intraday tooling) |
| 4 | S7 | Harden compute_pead_health.py transport | 🔴 STRONG | Commit retry/fallback in code |
| 5 | S2 | CHRONIC_WATCH flag | 🔴 STRONG | Implement in pre_market |
| 6 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Hold until S7 fixed; weigh candidate drought |
| 7 | S6 | Scheduler-gap investigation | 🔴 STRONG | Low urgency |
| 8 | M5 | Candidate-supply lane | 🔴 STRONG | Formalize or accept |
| 9 | M7 | Cash-drag / core sleeve | 🟡 MODERATE (promoted) | Awareness; decide whether to commission a SPY-sleeve backtest |
| 10 | K1 | KMX watchlist adjudication | 🟡 human action | Human reviews pending_review row |
| 11–14 | M1–M4 | See above | 🟡 MODERATE | Unchanged |
| — | W1, S3-V1, S3-V2 | See above | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*


## 2026-10-17 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-10-12 (one new entry since the 2026-10-03 review; the week of 2026-10-05 has NO entry — see N1). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = `[]` vs `portfolio.md` FLAT → 0/0 PASS.*

### What's new this cycle
- **N1 — Outage / missing-review finding (NEW, 1 week flagged).** The routine suite was down 2026-10-06→10-14 (9 sessions) and the Fri 2026-10-09 weekly_review never ran. Nothing was caught by any alert; it was discovered afterwards from a market_close backlog note. Book was flat, so no P&L impact — but the same outage with open positions would mean no stops managed, no reconciliation.
- Week of 2026-10-12: 0 fills, 100% cash (4th straight all-cash week). Portfolio 0.00% vs SPY −1.95% (cash helped this week).
- New watchlist `pending_review`: **AA (Alcoa, +23.8% EPS surprise)**. KMX still unadjudicated (3rd week). GS (+30%) was fully researched and DROPPED (~5.5/10, faded beat, PT cuts) — discipline held.
- `pead_health` realized_health_60d improved to −0.021% (n=387); still ELEVATED_BAR, fresh (expires 2026-10-22).
- Verified-unfixed this run: `routines/weekly_review.md:32` says 11%; `pre_market.md:99` and `market_open.md:19` also say "currently 11%" (strategy.md = 20%). `grep -c CHRONIC_WATCH routines/pre_market.md` = 0. `health_threshold_pct` still 0.0. `portfolio.md` = 393,740 bytes (up from 375,708).

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted; no new data, not re-tested |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED**; re-surfaced again as a "standing carry-forward". Not re-tested. |
| M7 — cash-drag / SPY sleeve | 0 | See below — newly STRONG by weeks-flagged but not backtested |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** Reasons: (1) `backtesting/data_cache/` is empty and no price-data fetch was made; (2) the only newly STRONG item (M7) is a portfolio-construction question, not a single rule change to the PEAD variant engine — a naive "SPY sleeve beats cash" test is trivially true in uptrends and would not meet the Step 4 out-of-sample / beat-the-benchmark discipline without a purpose-built sleeve-plus-PEAD script. Recommend the human explicitly commission it (see M7).

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, opening-range entry filter (Gate 6), S4 EDGAR shelf-registration scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert. Unchanged (count: 8). *Hygiene: lessons.md still lists S4/S5/S7b as pending carry-forwards although implemented.*

### 🔴 STRONG
- **N1 — Outage detection / heartbeat (NEW; promoted straight to STRONG on the "documented real loss pattern" clause: a 9-session silent outage + a skipped weekly_review).** Human applies this; this routine does not. **Recommend:** an external dead-man's switch (e.g. a scheduled check that posts to Discord if no routine commit lands on `main` within N hours on a market day, plus a weekly check that a weekly_review entry exists per past Friday). Highest urgency of the list because the risk is unbounded once positions are open. Not backtestable.
- **S9 — Sizing text 11% vs 20%** — now **three** files: `routines/weekly_review.md:32`, `routines/pre_market.md:99`, `routines/market_open.md:19` (market_open/pre_market are live order-sizing instructions, so this is more than cosmetic). Flagged 14+ consecutive weeks. **Fix:** change `11%` → `20%` in all three (or, if 11% is actually intended, edit strategy.md instead — strategy.md wins until then).
- **M6 — `portfolio.md` rotation.** 393,740 bytes (+18KB in two weeks). Archive embedded audit comments to a dated file under `memory/archive/`; needs human sign-off.
- **M7 — Cash-drag / always-on core sleeve (PROMOTED MODERATE→STRONG: now 3 distinct weeks — Sep-21, Sep-28, Oct-12).** Four straight all-cash weeks (flat since 2026-09-24). Evidence is mixed: cash helped in the SPY −1.95% week and hurt in up weeks. Candidate supply, not capital, is binding. Not auto-backtested this cycle (see above). **Options for the human:** (a) accept all-cash lulls as discipline; (b) commission a sleeve+PEAD backtest across 2022-2024 / 2025 / 2026 YTD with SPY buy-and-hold as the benchmark and 2025+2026 as out-of-sample; no strategy.md wording is endorsed until that exists.
- **S8 — Execution micro-gates vs fresh-print entries** (12+ weeks). Blocked: no intraday-bar backtest script. Human decides.
- **S7 — `compute_pead_health.py` transport reliability.** Overlay stayed fresh (computed 2026-10-15). Recommend committing retry/backoff. Outage (N1) strengthens the case for a loud failure alert.
- **S2 — `CHRONIC_WATCH` flag.** Still 0 mentions in pre_market.md. Verdict unchanged: implement.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30). Realized health now −0.021% — barely below the current 0.0 threshold, so the posture would flip to NORMAL on a tiny improvement either way. Recommendation unchanged: hold until S7 is durably fixed; no new data, not re-tested.
- **S6 — Scheduler-gap investigation.** **Re-prioritized: the Oct 6–14 outage is exactly a scheduler gap; prior "15 clean weeks" no longer holds.** Fold into N1.
- **M5 — Candidate-supply lane** (4+ weeks). The universe-cache screen-source gap keeps recurring: ≥10 S&P-constituent names (PAYC, NET, OKTA, SNOW, ANF, GNRC, KMX, AA, …) sit `pending_review` because they are absent from `universe.md`. Fixing the screen source / adjudicating the backlog is the cheapest candidate-supply lever. Not backtestable.

### 🟡 MODERATE (not backtested)
- **K1 — Watchlist adjudication (human action, not a rule):** KMX (+59.7%, 3rd week unadjudicated) and AA (+23.8%, commodity-cyclical caveat). Setting `active` is human-only; clearing rows stops the recurring re-flag.
- **M1** Orphan stop queue (2 wks) · **M2** Max concurrent 8→10 (1 wk, moot at 0/8) · **M3** GTC stop behavior (1 wk) · **M4** Sizing-correction process (1 wk) — unchanged.

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.** Do not re-test without a materially new out-of-sample year or a walk-forward design.

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | Heartbeat / outage detection (+ S6 scheduler gap) | 🔴 STRONG (new) | Human sets up external dead-man's switch |
| 2 | S9 | Fix 11%→20% in weekly_review:32, pre_market:99, market_open:19 | 🔴 STRONG (14 wks) | Human edit |
| 3 | M7 | Cash-drag / core sleeve | 🔴 STRONG (promoted, 3 wks) | Human decides; commission sleeve+PEAD backtest if interested |
| 4 | M5 | Candidate-supply lane / universe screen-source gap | 🔴 STRONG | Fix screen source; adjudicate K1 backlog |
| 5 | M6 | portfolio.md archive (394KB) | 🔴 STRONG | Human sign-off |
| 6 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/fallback |
| 7 | S2 | CHRONIC_WATCH flag | 🔴 STRONG | Implement |
| 8 | S8 | Execution micro-gates | 🔴 STRONG | Human decision |
| 9 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Hold until S7 fixed |
| 10 | K1 | KMX / AA adjudication | 🟡 human action | Review pending_review rows |
| 11–14 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*


## 2026-10-24 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-10-19 (one new entry since the 2026-10-17 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = `[]` vs `portfolio.md` FLAT → 0/0 PASS.*

### What's new this cycle
- Week of 2026-10-19: 0 fills, 100% cash (5th straight all-cash week; flat since the DELL exit 2026-09-24). Portfolio 0.00% vs SPY −0.46% (cash helped again).
- `realized_health_60d` worsened to −0.447% (n=373) from −0.021%. Still ELEVATED_BAR, fresh (expires 2026-10-25).
- BE (+34-40% EPS) cleared the >20% bar but was dropped on a negative reaction. CLF added to `pending_review`. The `pending_review` backlog is now ~22 names, all human-gated.
- Verified-unfixed this run: `11%` still in `routines/weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19` (strategy.md = 20%). `grep -c CHRONIC_WATCH routines/pre_market.md` = 0. `health_threshold_pct` = 0.0. No heartbeat/dead-man's-switch exists in the repo. `portfolio.md` = 420,713 bytes (up from 393,740).

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted; no new data, not re-tested |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Re-surfaced again as a "standing carry-forward". Not re-tested. |
| M7 — cash-drag / SPY sleeve | 0 | Not a single-rule change to the PEAD engine; needs a purpose-built script (human to commission) |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** `backtesting/data_cache/` is empty, no new STRONG item is a single-rule daily-bar change, and the only backtested candidate (S1) has no new data.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, opening-range entry filter (Gate 6), S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert (count: 8, unchanged).

### 🔴 STRONG
- **N1 — Outage detection / heartbeat (2 weeks flagged, top operational risk).** The Oct 6→14 silent outage is still unaddressed. Human applies this; this routine does not. **Recommend:** an external dead-man's switch that alerts if no routine commit lands on `main` on a market day, plus a weekly check that a weekly_review entry exists per Friday. Not backtestable.
- **K1/W2 — `pending_review` backlog adjudication (human action; escalated).** About 22 non-universe names are frozen. This is now effectively the whole candidate supply (see M5/M7). Setting a ticker `active` is human-only. **Recommend** one triage pass: activate the clear S&P-constituent screen-source gaps (PAYC, NET, OKTA, SNOW, AFRM, ANF, KMX, GNRC, EL), and drop the stale or out-of-scope names. Activation only lets pre_market score them. BE shows the gate still rejects fades.
- **S9 — Sizing text 11% vs 20%** in `weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19`. Flagged 14+ weeks. The latter two are live order-sizing instructions. **Fix:** change `11%` → `20%` in all three (or edit strategy.md if 11% is intended). strategy.md wins until then.
- **M5 — Candidate-supply lane / universe screen-source gap** (5+ weeks). Fix the screen source for S&P constituents missing from `universe.md`. Not backtestable.
- **M7 — Cash-drag / always-on core sleeve** (4 distinct weeks incl. Oct-19). Cash helped in the last two down-tape weeks and hurt in up weeks. Options: (a) accept all-cash lulls; (b) commission a sleeve+PEAD backtest over 2022-2024 / 2025 / 2026 YTD with SPY buy-and-hold as the benchmark and 2025+2026 as out-of-sample. No strategy.md wording is endorsed without it.
- **M6 — `portfolio.md` rotation.** 420,713 bytes, growing about 5-10KB per session. Archive embedded audit comments to `memory/archive/`. Needs human sign-off.
- **S7 — Harden `compute_pead_health.py`** (retry/backoff, loud alert if `computed_on` fails to advance). The overlay stayed fresh this cycle.
- **S2 — `CHRONIC_WATCH` flag.** Still 0 mentions. Recommend implementing.
- **S8 — Execution micro-gates vs fresh-print entries.** Blocked: no intraday-bar backtest script. Human decides.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30), not re-tested. Realized health is −0.447%, which would be NORMAL posture at −1.0%. The edge is weakening, so the case for applying it is weaker this week. Hold until S7 is fixed.
- **S6 — Scheduler gap.** Folded into N1.

### 🟡 MODERATE (not backtested)
- **M1** Orphan stop queue (2 wks) · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process. Unchanged.

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | Heartbeat / outage detection | 🔴 STRONG | Human sets up dead-man's switch |
| 2 | K1 | Adjudicate ~22-name pending_review backlog | 🔴 STRONG (human action) | Human triage pass |
| 3 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 4 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 5 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission sleeve backtest |
| 6 | M6 | portfolio.md archive (421KB) | 🔴 STRONG | Human sign-off |
| 7 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 8 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 9 | S8 | Execution micro-gates | 🔴 STRONG | Human decision |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Hold |
| 11–14 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

---

## 2026-10-31 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-10-26 (one new entry since the 2026-10-24 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [VRT 77 @ $243.32] vs `portfolio.md` VRT 77 @ $243.32 → 1/1 PASS.*

### What's new this cycle
- Week of 2026-10-26: the all-cash streak ended. VRT (Industrials, +21.4% EPS surprise, streak ≥3) was bought 2026-10-29 at 19.44% of equity. It is -4.3% to -4.4% unrealized (stop $223.85, ~3.9% below the mark). Portfolio -0.83% vs SPY -0.54%.
- `realized_health_60d` = -0.432% (n=344), ELEVATED_BAR, fresh (expires 2026-11-01).
- **The 11% vs 20% sizing discrepancy is now material.** VRT's 19.44% sizing is compliant with strategy.md (20%) but breaches the 11% still cited in `routines/weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19`. Verified unfixed this run. `CHRONIC_WATCH` count in pre_market.md = 0. `health_threshold_pct` = 0.0. `portfolio.md` = 448,598 bytes (up from 420,713).
- New proposal N2 (1 week): lower per-position cap for high-beta / high-ATR single names.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted; no new data, not re-tested |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** The VRT drawdown re-raises it (the DELL precedent). Not re-tested; a single open position is an anecdote, not new data. |
| N2 — per-position cap for high-ATR names | 0 | MODERATE (1 week); not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** `backtesting/data_cache/` is empty. No STRONG item is a single-rule daily-bar change that is not EXHAUSTED. S1 has no new data.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert, and an immediate stop after fill (VRT stop placed 17s after the fill, so M1's orphan-stop concern did not recur).

### 🔴 STRONG
- **S9 — Sizing text 11% vs 20% (15+ weeks, NOW MATERIAL; top item).** `weekly_review.md:32`, `pre_market.md:99` and `market_open.md:19` still say 11%. VRT was sized at 19.44%. strategy.md wins per CLAUDE.md, so the entry was compliant. **Human applies this; this routine does not.** Confirm the intended cap. If 20% is intended, change `11%` → `20%` in all three files. If 11% is intended, edit strategy.md "Max position size at entry" and treat VRT as ~8 pts oversized.
- **N1 — Outage detection / heartbeat (3 weeks flagged).** This is more urgent now that the book is no longer flat. Recommend an external dead-man's switch alerting if no routine commit lands on `main` on a market day. Not backtestable.
- **K1/W2 — `pending_review` backlog adjudication (human action).** About 22 names are frozen. The funnel produced exactly one qualifier (VRT) in ~30 sessions. Recommend one triage pass (activate PAYC, NET, OKTA, SNOW, AFRM, ANF, KMX, GNRC, EL; drop stale names).
- **M5 — Universe screen-source gap** (6+ weeks). Not backtestable.
- **M7 — Cash-drag / core sleeve** (5 weeks). Unchanged. Commission a sleeve+PEAD backtest if wanted: 2022-2024 in-sample, 2025 and 2026 out-of-sample, SPY buy-and-hold as benchmark. No wording endorsed.
- **M6 — `portfolio.md` rotation.** 448,598 bytes, growing. Archive embedded audit comments with human sign-off.
- **S7 — Harden `compute_pead_health.py`** (retry/backoff, loud alert if `computed_on` fails to advance).
- **S2 — `CHRONIC_WATCH` flag.** Still 0 mentions.
- **S8 — Execution micro-gates.** Blocked: no intraday-bar script.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported on 2026-06-30, not re-tested. Realized health is -0.432%, which would give NORMAL posture at -1.0%. VRT's early drawdown argues for holding. Hold until S7 is fixed.
- **S6 — Scheduler gap.** Folded into N1.

### 🟡 MODERATE (not backtested)
- **N2 — Lower per-position cap / ATR-scaled sizing for high-beta single names (1 week).** A 19% position dropped 4.3% in 2 sessions. Evidence that would promote it: a second week flagged, or a closed high-ATR loss. Related to the exhausted S3-V2, so any test must be a sizing rule, not another stop variant.
- **M1** Orphan stop queue (concern did not recur) · **M2** Max concurrent 8→10 (moot at 1/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | S9 | 11%→20% in 3 routine files (VRT at 19.44%) | 🔴 STRONG | Human confirms cap, edits files |
| 2 | N1 | Heartbeat / outage detection | 🔴 STRONG | Human sets up dead-man's switch |
| 3 | K1 | Adjudicate ~22-name pending_review backlog | 🔴 STRONG (human action) | Human triage pass |
| 4 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 5 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 6 | M6 | portfolio.md archive (449KB) | 🔴 STRONG | Human sign-off |
| 7 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 8 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 9 | S8 | Execution micro-gates | 🔴 STRONG | Human decision |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Hold |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

---

## 2026-11-07 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-11-02 (one new entry since the 2026-10-31 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0/0) → PASS.*

### What's new this cycle
- Week of 2026-11-02: VRT (opened 2026-10-29 at ~19.4% of equity) was stopped out Mon Nov-2 at -8.01% (-$1,500.95) after 4 trading days. Thesis was intact, so it was a pure mechanical stop on an AI-capex risk-off tape. Portfolio -0.70% vs SPY -2.69% (+1.99 pts), but the outperformance was largely accidental.
- **🚨 `market_open` produced zero commits Mon–Fri.** pre_market queued REGN + LLY buy plans on four sessions and none executed. The execution arm was silently dark while every other routine committed green. This is the concrete failure that N1 (heartbeat) was written to catch, and it is now realized, not hypothetical.
- Book is FLAT (100% cash, equity $94,946.98). PEAD health flipped to NORMAL (+0.358%, n=291, fresh until 2026-11-08). Regime is BULL but razor-thin (SPY $733.43 vs 200MA $730.12).
- Unchanged carry-forwards verified this run: `11%` still in `weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19`; `CHRONIC_WATCH` count in pre_market.md = 0; `portfolio.md` = 461,901 bytes (up from 448,598).
- N2 (lower cap / ATR-scaled sizing for high-ATR names) is now flagged in 2 distinct weeks (Oct-26, Nov-2).

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted; no new data. Posture is now NORMAL at realized health +0.358%, so the proposal is moot at current readings. Not re-tested. |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** The VRT stop-out (second DELL-style shake-out) re-raises it. Two closed trades are anecdotes, not a new test period. Not re-tested. |
| N2 — per-position cap for high-ATR names | 0 | MODERATE (2 weeks); not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** `backtesting/data_cache/` is empty. No STRONG item is a single-rule daily-bar change that is not EXHAUSTED, and S1 has no new data.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule (correctly not triggered Nov-6), partial profit-lock at +10%, 20% position cap in strategy.md, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert, immediate stop after fill (VRT stop executed mechanically at -8.01%).

### 🔴 STRONG
- **N1 — Outage detection / heartbeat (4 weeks flagged; NOW REALIZED, top item).** market_open was dark all of Nov 2–6. Human applies this; this routine does not. **Recommend (a)** verify the market_open scheduled task is enabled and firing (check the scheduler and last-run status), and **(b)** an external dead-man's switch that alerts if any expected routine has no commit on `main` within its window on a market day, with a LOUD alert specifically when market_open is missing on a day whose `plan.md` has a non-empty planned-buys/sells table. Not backtestable.
- **S9 — Sizing text 11% vs 20% (16+ weeks).** `weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19` still say 11%. It matters now because REGN/LLY plans are queued and market_open will size from the 11% text if the human fixes the scheduler. strategy.md (20%) wins per CLAUDE.md. **Fix:** change `11%` → `20%` in all three, or edit strategy.md if 11% is intended. Human applies this; this routine does not.
- **K1/W2 — `pending_review` backlog adjudication (human action).** About 22 names are frozen. Recommend one triage pass (activate PAYC, NET, OKTA, SNOW, AFRM, ANF, KMX, GNRC, EL; drop stale names).
- **M5 — Universe screen-source gap** (7+ weeks). Not backtestable.
- **M7 — Cash-drag / core sleeve** (6 weeks). Cash helped in this correction week, but partly by accident (the execution routine never ran). Commission a sleeve+PEAD backtest if wanted: 2022-2024 in-sample, 2025 and 2026 YTD out-of-sample, SPY buy-and-hold as benchmark. No wording endorsed.
- **M6 — `portfolio.md` rotation.** 461,901 bytes, growing. Archive embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows in trade_log.md.
- **S7 — Harden `compute_pead_health.py`** (retry/backoff, loud alert if `computed_on` fails to advance). The overlay stayed fresh this cycle.
- **S2 — `CHRONIC_WATCH` flag.** Still 0 mentions.
- **S8 — Execution micro-gates.** Blocked: no intraday-bar script.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30), not re-tested, currently moot (posture NORMAL). Hold.
- **S6 — Scheduler gap.** Folded into N1; the market_open outage is its concrete instance.

### 🟡 MODERATE (not backtested)
- **N2 — Lower per-position cap / ATR-scaled sizing for high-beta single names (2 weeks).** VRT at ~19.4% was stopped at -8% within 4 sessions with an intact thesis. This sits on the line with STRONG (documented real-money loss), but the loss is also covered by the exhausted S3-V2, and the sample is two closed trades. Evidence that would promote it: a third flagged week, or a purpose-built sizing backtest commissioned by the human (must be a sizing rule, not another stop variant).
- **M1** Orphan stop queue (did not recur) · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | Heartbeat / fix market_open scheduler | 🔴 STRONG | Human checks scheduler now; adds dead-man's switch |
| 2 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit (before market_open resumes) |
| 3 | K1 | Adjudicate ~22-name pending_review backlog | 🔴 STRONG (human action) | Human triage pass |
| 4 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 5 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 6 | M6 | portfolio.md archive (462KB) | 🔴 STRONG | Human sign-off |
| 7 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 8 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 9 | S8 | Execution micro-gates | 🔴 STRONG | Human decision |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Hold (moot) |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

---

## 2026-11-14 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-11-09 (one new entry since the 2026-11-07 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS.*

### What's new this cycle
- Week of 2026-11-09: book was 100% cash all week. Portfolio 0.00% vs SPY +2.57% (−2.57 pts). Last week cash beat SPY by ~2 pts. This week it lost by ~2.6 pts. The cash-drag trade-off has now shown up in both directions in back-to-back weeks.
- **market_open committed on only 1 of 5 sessions (Nov-13).** The git log for Nov 9–13 has pre_market, midday and market_close every day, but market_open only on Nov-13. On Nov-13 it ran and committed even with 0 orders, so a missing commit most likely means it did not run. Nov-12 carried a queued REGN buy and has no market_open commit. midday Nov-12 wrote "market_open declined REGN", but that was an inference from 0 fills, not evidence of a run. N1 is improved over last week's 0/5 but is not fixed.
- **REGN conversion failure.** It was planned 5 sessions and never entered. Nov-13 was a legitimate Gate 6e rejection (price $948.96 < ORH $953.21). Nov-12 was the routine being absent. lessons.md now asks explicitly for a starter-entry, limit-into-weakness or defer-count→drop rule. That is the same S8 question (execution micro-gates vs fresh-print leaders) raised again with a new case.
- Carry-forwards re-verified this run: `11%` still in `routines/weekly_review.md:32`, `routines/pre_market.md:99`, `routines/market_open.md:19`. `CHRONIC_WATCH` count in pre_market.md = 0. `portfolio.md` = 478,763 bytes (up from 461,901, ~+17KB/week). `backtesting/data_cache/` holds only `.gitkeep`.
- PEAD posture is ELEVATED_BAR again (realized_health_60d −0.951%, n=260; computed 2026-11-08, expires 2026-11-15). Regime BULL (SPY ~3.5% above 200MA).
- N2 (high-ATR sizing cap) was not re-flagged this week. It stays at 2 weeks.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted. Realized health is −0.951%, just inside a −1.0% threshold, so S1 **would flip posture to NORMAL at the current reading**. No new test period, so not re-tested. |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested. |
| N2 — per-position cap for high-ATR names | 0 | MODERATE (2 weeks); not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| S8 — execution micro-gates | 0 | Needs intraday-bar backtest infra (none exists) |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** Every STRONG item is in one of four groups. Procedural: N1, S9, K1, M5, M6, S7, S2. Needs tooling that does not exist: S8 (intraday bars), M7 (sleeve script). EXHAUSTED: S3-V2. Already OOS-tested with no new period since: S1. No STRONG item is a non-exhausted, single-rule daily-bar change.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, opening-range entry filter (Gate 6e worked as designed on REGN Nov-13), S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert, immediate stop after fill.

### 🔴 STRONG
- **N1 — market_open reliability + heartbeat (5 weeks flagged; realized two weeks running).** It committed 0/5 sessions last week and 1/5 this week, and it missed the one Mon–Thu session with a queued buy. Human applies this; this routine does not. **Recommend:** (a) check the market_open scheduled task's run history for Nov 9–12 (missing firing vs. a run that failed before committing); (b) add an external dead-man's switch that alerts LOUDLY when market_open has no commit on `main` by ~10:30 ET on a market day, especially when `plan.md` has a non-empty planned-buys/sells table. A cheap stopgap: midday checks for a same-day market_open commit and posts a Discord alert if there is none, instead of inferring "declined" from 0 fills.
- **S8 — Execution micro-gates vs momentum/fresh-print leaders (13+ weeks; re-escalated by REGN).** Precedents: LLY 9 defers (Aug), DELL 8 defers then a clean fill (Sep), REGN 5 sessions / 0 entries (Nov). lessons.md offers three options: (a) a 1/3 starter at a limit after ≥3 chase-guard-only defers, adding on confirmation; (b) a limit-into-weakness bid below the ORH; (c) a defer-count→drop rule. Blocked from backtest: no intraday-bar script exists, and Gate 6e is an intraday rule. **Option (c) needs no backtest.** It is a hygiene rule that stops the daily re-plan / re-defer cycle, and the human could adopt it independently. No strategy.md wording is endorsed for (a) or (b).
- **S9 — Sizing text 11% vs 20% (17+ weeks).** `weekly_review.md:32`, `pre_market.md:99`, `market_open.md:19` still say 11%. The Nov-13 REGN plan was sized at 19 shares × $958 ≈ 19.2%, so the live routines are already following strategy.md (20%), which wins per CLAUDE.md. **Fix:** change `11%` → `20%` in all three files, or edit strategy.md if 11% is intended. Human applies this.
- **M7 — Cash-drag / core sleeve (7 weeks; now two-sided evidence).** Over two weeks: +1.99 pts (Nov 2–6, falling tape) and −2.57 pts (Nov 9–13, rising tape), net roughly −0.6 pts. Being all cash is an unhedged directional bet, not a neutral position. Commission a sleeve+PEAD backtest if wanted: 2022-2024 in-sample, 2025 and 2026 YTD out-of-sample, SPY buy-and-hold benchmark. No wording endorsed.
- **K1/W2 — `pending_review` backlog (~25 names; human action).** REGN is the only in-cache qualifier, so the funnel keeps re-planning one name. One triage pass would widen supply.
- **M6 — `portfolio.md` rotation.** 478,763 bytes, growing ~17KB/week. Archive the embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows in trade_log.md.
- **M5 — Universe screen-source gap** (8+ weeks). Not backtestable.
- **S7 — Harden `compute_pead_health.py`.** Overlay stayed fresh. Unchanged.
- **S2 — `CHRONIC_WATCH` flag.** Still 0 mentions. Moot while flat.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30), not applied. **No longer moot:** at −0.951% it would make posture NORMAL (15% bar, 5/week cap) instead of ELEVATED_BAR. That would not have changed REGN (it cleared >20% anyway), but it would widen the funnel. Human decision. The change is `HEALTH_THRESHOLD` 0.0 → −1.0 in `compute_pead_health.py` (pead_health.md still shows `health_threshold_pct: 0.0`), not a strategy.md edit. Details are in the 2026-06-30 entry.
- **S6 — Scheduler gap.** Folded into N1.

### 🟡 MODERATE (not backtested)
- **N2 — Lower per-position cap / ATR-scaled sizing for high-beta names (2 weeks: Oct-26, Nov-2; not re-flagged Nov-9).** Evidence that would promote it: a third flagged week or a human-commissioned sizing backtest (a sizing rule, not another stop variant).
- **M1** Orphan stop queue (did not recur) · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded by the partial profit-lock.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | market_open reliability + heartbeat | 🔴 STRONG | Check scheduled-task run history for Nov 9–12; add dead-man's switch / midday commit-check |
| 2 | S8 | Micro-gates vs momentum leaders (REGN 5 defers) | 🔴 STRONG | Human decides; defer-count→drop needs no backtest |
| 3 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 4 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 5 | K1 | Adjudicate ~25-name pending_review backlog | 🔴 STRONG (human action) | Triage pass |
| 6 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Live again: would flip posture to NORMAL at −0.951% |
| 7 | M6 | portfolio.md archive (479KB) | 🔴 STRONG | Human sign-off |
| 8 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 9 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 10 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

---

## 2026-11-21 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-11-16 (one new entry since the 2026-11-14 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. Equity $94,946.98, 100% cash.*

### What's new this cycle
- Week of 2026-11-16: book 100% cash all week. Portfolio 0.00% vs SPY −8.43% (+8.43 pts). SPY crashed ~8% and flipped to **BEAR** (Nov-18 close below the 200MA, −2.3% below by Nov-19). PEAD posture ELEVATED_BAR (realized_health_60d −0.358%, n=163). Effective cap: 2 new/week, >20% EPS bar for all sectors.
- **🚨 market_open made ZERO commits Mon–Fri (Nov 16–20), verified again from `git log` this run.** The last `market_open:` commit is 2026-11-13. Over the last three weeks it ran on **1 of 15 sessions**. REGN was planned on all 5 sessions and never executed. The "10th consecutive defer" wording in midday/portfolio.md is wrong: this week's misses were the routine not running, not Gate 6e decisions.
- Cash-drag evidence now covers three weeks: +2.0 (Nov 2–6), −2.6 (Nov 9–13), +8.4 pts (Nov 16–20). The all-cash posture is a directional bet whose sign follows the tape.
- Carry-forwards re-verified this run: `11%` still in `routines/weekly_review.md:32`, `routines/pre_market.md:99`, `routines/market_open.md:19`. `CHRONIC_WATCH` count in pre_market.md = 0. `portfolio.md` = **499,299 bytes** (up from 478,763, ~+20KB/week). `backtesting/data_cache/` holds only `.gitkeep`. `pead_health.md` still `health_threshold_pct: 0.0`.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted. At −0.358%, S1 **would set posture to NORMAL**. No new test period, so not re-tested. |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested. |
| N2 — per-position cap for high-ATR names | 0 | MODERATE (2 weeks); not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| S8 — execution micro-gates | 0 | Needs intraday-bar backtest infra (none exists) |
| All others | 0 | Procedural or not daily-bar-backtestable |

**No formal backtest was run this cycle.** The STRONG items fall into the same groups as last week. Procedural: N1, S9, K1, M5, M6, S7, S2. Needs missing tooling: S8 (intraday bars), M7 (sleeve script). EXHAUSTED: S3-V2. OOS-tested with no new period since: S1.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate (fired correctly on the Nov-18 bear flip), opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert, immediate stop after fill.

### 🔴 STRONG
- **N1 — market_open trigger BROKEN + heartbeat (6 weeks flagged; full-week outage again, 1/15 sessions over 3 weeks).** It should now be treated as broken, not intermittent. Human applies this; this routine does not. **Recommend:** (a) open the market_open scheduled task and check whether it is enabled, what its cron/time zone is, and what its last-run status is (does not fire vs. fires and dies before committing), then repair or recreate it; (b) add a dead-man's switch: midday checks for a same-day `market_open:` commit and posts a LOUD Discord alert if there is none, especially when `plan.md` has a non-empty planned-buys/sells table; (c) correct the midday/portfolio.md wording so a missing run is not logged as "deferred by chase-guard." With the book flat this was harmless. With an open position needing a stop or trail at the open, it would be dangerous.
- **S8 — Execution micro-gates vs momentum leaders (14+ weeks).** REGN has ~10 planned-not-entered sessions, but this week's misses belong to N1, not Gate 6e. Fix N1 first so S8 can be judged on real gate decisions. Option (c), defer-count→drop, still needs no backtest. Options (a) starter entry and (b) limit-into-weakness are blocked on intraday-bar infra. No strategy.md wording is endorsed.
- **M7 — Cash-drag / core sleeve (8 weeks; three weeks of two-sided evidence, +2.0 / −2.6 / +8.4 pts).** Commission a sleeve+PEAD backtest if wanted (2022-2024 in-sample, 2025 and 2026 YTD out-of-sample, SPY buy-and-hold benchmark). No wording endorsed.
- **S9 — Sizing text 11% vs 20% (18+ weeks).** Three routine files still say 11%. Daily plans size to 20% per strategy.md, which wins. **Fix:** change `11%` → `20%` in all three, or edit strategy.md if 11% is intended. Human applies this.
- **M6 — `portfolio.md` rotation.** Now ~499KB, close to 0.5MB and already past the single-read limit. Archive the embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows.
- **K1/W2 — `pending_review` backlog (~22-28 names; human triage).**
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported (2026-06-30), not applied. At −0.358% it would set posture to NORMAL. Under the current BEAR regime the >20%-all-sectors bar and 2/week cap apply anyway, so applying S1 would change nothing in practice until SPY recovers above its 200MA. Change: `HEALTH_THRESHOLD` 0.0 → −1.0 in `compute_pead_health.py`. Human decision.
- **M5** Universe screen-source gap (9+ weeks) · **S7** Harden `compute_pead_health.py` (overlay fresh) · **S2** `CHRONIC_WATCH` (0 mentions; moot while flat) · **S6** folded into N1.

### 🟡 MODERATE (not backtested)
- **N2 — High-ATR name sizing cap (2 weeks: Oct-26, Nov-2; not re-flagged).** Promote on a third flagged week or a human-commissioned sizing backtest.
- **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | market_open trigger broken (1/15 sessions) + heartbeat | 🔴 STRONG | Human inspects/repairs scheduled task NOW; midday commit-check alert |
| 2 | S8 | Micro-gates vs momentum leaders | 🔴 STRONG | After N1 fix; defer-count→drop needs no backtest |
| 3 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 4 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 5 | M6 | portfolio.md archive (499KB) | 🔴 STRONG | Human sign-off |
| 6 | K1 | pending_review backlog | 🔴 STRONG (human action) | Triage pass |
| 7 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Would flip to NORMAL; no effect under BEAR regime |
| 8 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 9 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 10 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

---

## 2026-11-28 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-11-23 (one new entry since the 2026-11-21 review). `memory/strategy.md` read fresh, unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- Week of 2026-11-23 (4 sessions, Thanksgiving week): book 100% cash all week. Portfolio 0.00% vs SPY +5.53% from the Fri close (−5.53 pts), or +0.63% from the Mon open (−0.63 pts). Regime BEAR all week, but SPY closed Nov-27 at $728.86, only ~0.2% below the 200MA ($730.29). A flip back to BULL is close.
- **PEAD health got worse:** realized_health_60d **−3.468%** (n=175), down from −0.358%. ELEVATED_BAR stays on.
- **🚨 market_open had zero commits again (Nov 23–27), checked in `git log` this run.** The last `market_open:` commit is still 2026-11-13. That is **4 weeks running, and it ran on only 1 of ~19 sessions.** REGN was planned for Fri Nov-27 (19 @ $980, stop $901.60) and was never executed.
- **NEW: pre_market also missed sessions.** Checked in `git log`: there were no pre_market commits on Mon Nov-23 or Wed Nov-25 (it ran Tue and Fri). The outage is no longer limited to market_open. This is folded into N1 below.
- Cash-drag evidence now covers four weeks: +2.0 / −2.6 / +8.4 / −0.6 to −5.5 pts.
- Carry-forwards re-checked this run: `11%` is still in `routines/weekly_review.md:32`. Note: `routines/pre_market.md:99` and `routines/market_open.md:19` no longer print a literal "11%" on the matched lines (they point to the strategy.md field). The human should still check those files for any leftover 11% text. `CHRONIC_WATCH` in pre_market.md = 0. `portfolio.md` = **515,651 bytes** (up from 499,299, ~+16KB/week). `backtesting/data_cache/` holds only `.gitkeep`. `pead_health.md` is still `health_threshold_pct: 0.0`.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | Not exhausted, no new test period. **At −3.468%, S1 would no longer flip posture to NORMAL** (−3.468 < −1.0). It would make no difference right now. |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested. |
| N2 — per-position cap for high-ATR names | 0 | MODERATE (2 weeks); not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| S8 — execution micro-gates | 0 | Needs intraday-bar backtest tooling (none exists) |
| All others | 0 | Procedural, or can't be backtested on daily bars |

**No formal backtest was run this cycle.** The STRONG items fall into the same groups as before. Procedural: N1, S9, K1, M5, M6, S7, S2. Needs missing tooling: S8, M7. EXHAUSTED: S3-V2. Already OOS-tested with no new period since: S1.

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan, S7b PEAD-stall Discord alert, immediate stop after fill. The ELEVATED_BAR selection filter also worked as intended this week: CEG beat by +30% but was dropped on negative drift.

### 🔴 STRONG
- **N1 — Scheduler outage: market_open (4 weeks, 1/~19 sessions) plus NEW pre_market gaps (Nov-23, Nov-25) + heartbeat. Flagged 7 weeks.** Human applies this; this routine does not. **Recommend:** (a) open both the market_open and pre_market scheduled tasks and check that each is enabled, its cron/time zone, and its last-run status, then repair or recreate them; (b) add a dead-man's switch: midday checks for same-day `pre_market:` and `market_open:` commits and posts a LOUD Discord alert if either is missing, with extra emphasis when `plan.md` has planned buys/sells. Urgency is rising: SPY is ~0.2% below its 200MA, so a BULL flip would raise the weekly cap from 2 to 5. A dead execution arm would then leave more planned trades unexecuted. And once positions are open, a missing market_open means no stop gets placed after a fill.
- **S8 — Execution micro-gates vs momentum leaders (15+ weeks).** REGN now has ~11 planned-not-entered sessions, and most of those coincide with market_open not running. Fix N1 first. Option (c), defer-count→drop, needs no backtest. Options (a) and (b) need intraday tooling. No wording is endorsed.
- **M7 — Cash-drag / core sleeve (9 weeks; four weeks of two-sided evidence).** Commission a sleeve+PEAD backtest if wanted (2022-2024 in-sample; 2025 and 2026 YTD out-of-sample; SPY buy-and-hold benchmark). No wording is endorsed.
- **S9 — Sizing text 11% vs 20% (19+ weeks).** `routines/weekly_review.md:32` still says "11% cap". Change it to 20%, or edit strategy.md if 11% is what you want. Human applies this.
- **M6 — `portfolio.md` rotation.** Now ~516KB and over the single-read limit, growing ~16KB/week. Archive the embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows.
- **K1/W2 — `pending_review` backlog (~22-28 names; human triage).**
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported but not applied. **Downgraded in urgency:** health at −3.468% fails both the 0.0 and −1.0 thresholds, so applying it now would change nothing. Keep it on file; it matters only after health recovers to between −1.0% and 0.0%.
- **M5** Universe screen-source gap (10+ weeks) · **S7** Harden `compute_pead_health.py` (overlay fresh, computed 2026-11-22) · **S2** `CHRONIC_WATCH` (0 mentions; moot while flat) · **S6** folded into N1.

### 🟡 MODERATE (not backtested)
- **N2 — High-ATR name sizing cap (2 weeks; not re-flagged).** Promote on a third flagged week or a human-commissioned backtest.
- **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | market_open (1/~19) + pre_market gaps; heartbeat | 🔴 STRONG | Human inspects/repairs BOTH scheduled tasks; midday commit-check alert |
| 2 | S8 | Micro-gates vs momentum leaders | 🔴 STRONG | After N1; defer-count→drop needs no backtest |
| 3 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 4 | S9 | 11%→20% in weekly_review.md | 🔴 STRONG | Human edit |
| 5 | M6 | portfolio.md archive (516KB) | 🔴 STRONG | Human sign-off |
| 6 | K1 | pending_review backlog | 🔴 STRONG (human action) | Triage pass |
| 7 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 8 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 9 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | No effect at −3.47% health; hold |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md` or any live routine file.*

## 2026-12-05 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-11-30 (one new entry since the 2026-11-28 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. `/v2/orders?status=open` = []. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- **🎯 ROOT CAUSE FOUND for N1, the market_open outage (checked this run with a read-only listing of the account's scheduled tasks).** Every trading scheduled task uses a **UTC cron with no `CRON_TZ`**, and none was shifted when US daylight saving ended on **Sun 2026-11-01**. Since then every routine fires **one hour earlier in ET** than it was designed to:

  | Scheduled task | Cron (UTC) | Fired in ET under EDT (≤ Oct 31) | Fires in ET under EST (now) | Effect |
  |---|---|---|---|---|
  | pre_market | `0 12 * * 1-5` | 08:00 | 07:00 | Still pre-open; harmless |
  | **market_open** | `50 13 * * 1-5` | 09:50 | **08:50, 40 min BEFORE the open** | `/v2/clock` reports `is_open=false`, so the routine posts "market closed — skipping" and exits **without a commit**. Last run: Fri Dec-04, fired 13:50:55Z, finished 13:52:01Z (66 s), status SUCCEEDED. This is exactly the "dark execution arm" pattern. |
  | midday | `0 16 * * 1-5` | 12:00 | 11:00 | Still intraday; ok |
  | **market_close** | `45 19 * * 1-5` | 15:45 | **14:45** | Explains the "market_close fires ~73 min early" defect in lessons.md |
  | weekly_review | `0 21 * * 5` | 17:00 | 16:00 | The routine expects 16:30; borderline |
  | strategy_review | `0 14 * * 6` | 10:00 | 09:00 | Harmless |

  The market_open scheduled task is **enabled and firing every weekday**, and its last-run status is SUCCEEDED. That is why nothing ever looked broken: the routine runs, correctly sees a closed market, and exits. The timing lines up with the evidence. Market_open was healthy through Oct-30 (VRT executed 10-29; the 10-30 run is logged in portfolio.md), and the outage began right after the Nov-1 DST change. The isolated 2026-11-13 commit reported by earlier reviews is unexplained (it may have been a manual or late run). The **pre_market gaps on Nov-23/25 have a different, still-unknown cause**: pre_market ran all 5 sessions this week, and its 07:00 ET fire time is still valid.
- Week of 2026-11-30: book 100% cash all week. Portfolio 0.00% vs SPY −0.10% (+0.10 pts), or vs SPY −0.49% from the Mon open (+0.49 pts). Regime went BEAR → BULL on Dec-1 (SPY reclaimed its 200MA), the "bull-and-weak" case. PEAD health was **−3.234%** (n=180, up from −3.468%), so ELEVATED_BAR stays on. REGN was planned Mon (18 @ $1,000) and never executed (market_open skipped, see above). REGN then aged out as stale Tue–Fri. pre_market ran all 5 sessions.
- Cash-drag evidence now covers five weeks: +2.0 / −2.6 / +8.4 / −0.6 to −5.5 / +0.1 to +0.5 pts.
- **Correction to the 2026-11-28 entry:** that entry said `routines/pre_market.md:99` and `routines/market_open.md:19` no longer contain "11%". **They do:** both still say "(currently **11%**)", and so does `routines/weekly_review.md:32`. Three files carry the stale value.
- Carry-forwards re-checked this run: `portfolio.md` = **537,163 bytes** (up from 515,651, ~+21KB/week). `backtesting/data_cache/` holds only `.gitkeep`. `CHRONIC_WATCH` in pre_market.md = 0. watchlist has 27 `pending_review` mentions. `pead_health.md` is still `health_threshold_pct: 0.0`.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | No new test period. Would change nothing at −3.234% health |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested |
| N2 — per-position cap for high-ATR names | 0 | MODERATE; not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| S8 — execution micro-gates | 0 | Needs intraday-bar backtest tooling (none exists) |
| All others | 0 | Procedural, or can't be backtested on daily bars |

**No formal backtest was run this cycle.** Every STRONG item falls into one of these groups: procedural or configuration (N1, S9, K1, M5, M6, S7, S2), needs missing tooling (S8, M7), EXHAUSTED (S3-V2), or already OOS-tested with no new period since (S1).

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan (it correctly dropped DELL this week), S7b PEAD-stall Discord alert, immediate stop after fill, ELEVATED_BAR selection filter (it correctly dropped CRM, VEEV, KR, MRVL, and CPRT this week).

### 🔴 STRONG
- **N1 — Scheduler: DST/UTC cron drift (ROOT CAUSE IDENTIFIED). Flagged 8 weeks.** Human applies this; this routine does not, and it changed no scheduled task. **Recommend:** edit each trading scheduled task to an ET-anchored cron so it survives future DST changes. Example: market_open `CRON_TZ=America/New_York 50 9 * * 1-5`, pre_market `CRON_TZ=America/New_York 0 8 * * 1-5`, midday `CRON_TZ=America/New_York 0 12 * * 1-5`, market_close `CRON_TZ=America/New_York 45 15 * * 1-5`, weekly_review `CRON_TZ=America/New_York 30 16 * * 5`, strategy_review `CRON_TZ=America/New_York 0 10 * * 6`. The minimal fix is to shift the UTC hours +1, but that breaks again in March. **Also:** (b) keep the heartbeat recommendation, adjusted. market_open's skip path should post a distinct LOUD alert when the clock says closed on a weekday that is not a holiday and `plan.md` has planned actions; a plain "market closed — skipping" hid this for 5 weeks. (c) Investigate the Nov-23 and Nov-25 pre_market gaps separately. **Urgency: high.** The regime is now BULL. Once health recovers, the weekly cap goes back to 5, and with open positions a skipped market_open also means no stop gets placed after a fill. Next fire is Mon Dec-07 at 08:50 ET, which will skip again unless the cron is fixed.
- **S8 — Execution micro-gates vs momentum leaders (16+ weeks).** REGN logged ~13 planned-not-entered sessions, and most of them were caused by N1. REGN has now gone stale, so re-assess after N1 is fixed. Option (c), defer-count→drop, needs no backtest. Options (a) and (b) need intraday tooling. No wording is endorsed.
- **M7 — Cash-drag / core sleeve (10 weeks; five weeks of two-sided evidence).** Some of the cash drag is an N1 artifact, because planned trades were never executed. Commission a sleeve+PEAD backtest if wanted (2022-2024 in-sample; 2025 and 2026 YTD out-of-sample; SPY buy-and-hold benchmark). No wording is endorsed.
- **S9 — Sizing text 11% vs 20% (20+ weeks).** Three routine files still say 11%: `routines/pre_market.md:99`, `routines/market_open.md:19`, and `routines/weekly_review.md:32`. Change them to 20%, or edit strategy.md if 11% is what you want. Human applies this.
- **M6 — `portfolio.md` rotation.** Now ~537KB and growing ~21KB/week. Archive the embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows.
- **K1/W2 — `pending_review` backlog (~22-28 names including DKS; human triage).**
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported but not applied. No effect at −3.234% health; hold.
- **M5** Universe screen-source gap · **S7** Harden `compute_pead_health.py` (overlay fresh; computed 2026-11-29) · **S2** `CHRONIC_WATCH` (moot while flat).

### 🟡 MODERATE (not backtested)
- **N2 — High-ATR name sizing cap (2 weeks; not re-flagged).** Promote on a third flagged week or a commissioned backtest.
- **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**
- **Market_close early-fire defect:** folded into N1 (same root cause).

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | UTC cron drift after DST: market_open fires 08:50 ET and skips | 🔴 STRONG | Human re-schedules the trading tasks with `CRON_TZ=America/New_York` before Mon Dec-07; louder skip alert |
| 2 | S8 | Micro-gates vs momentum leaders | 🔴 STRONG | Re-assess after N1 |
| 3 | M7 | Cash-drag / core sleeve | 🔴 STRONG | Decide; commission backtest |
| 4 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 5 | M6 | portfolio.md archive (537KB) | 🔴 STRONG | Human sign-off |
| 6 | K1 | pending_review backlog | 🔴 STRONG (human action) | Triage pass |
| 7 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 8 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 9 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | No effect at −3.23% health; hold |
| 11 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 12–15 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md`, any live routine file, or any scheduled task.*

---

## 2026-12-12 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-12-07 (one new entry since the 2026-12-05 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. `/v2/orders?status=open` = []. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- **🚨 N1 has NOT been fixed.** A read-only listing of the account's scheduled tasks this run shows that every trading task still has the same UTC cron. None has been edited since 2026-10-15 (`updated_at`). market_open is still `50 13 * * 1-5` and fires at 08:50 ET under EST. Its next fire, **Mon Dec-14 13:50Z**, will skip again: the clock gate sees `is_open=false` and the routine exits without a commit. The outage reached its **sixth full week** (Dec 7–11: 0 market_open commits). Only tape luck kept it harmless: pre_market planned 0 buys all week. The fix is still a one-line edit per scheduled task, and the human has to make it.
- **Note on the weekly_review's suggested fix.** lessons.md (Dec-11) suggests moving market_open to "~14:35 UTC during EST". That is a pure-UTC shift and **breaks again on Sun 2027-03-14** when DST resumes. Prefer the ET-anchored form `CRON_TZ=America/New_York …` (see N1 below). Observed fires run ~10–14 min after the cron minute (for example, pre_market `0 12` fired at 12:14Z). So `50 9` ET lands at ~09:50–10:05 ET, which is fine. `35 9` would also work if the human wants earlier fills.
- **New sub-finding: the pre_market Fri Dec-11 gap is NOT a DST/clock problem.** The task fired at 12:14:32Z (07:14 ET), its run status was SUCCEEDED, and it finished in ~2.6 min with no unpushed work and **no commit**. The plan archive for Dec-11 was written by market_close, not pre_market. At 07:14 ET `next_open` is the same day, so the pre_market holiday gate should not have tripped. This matches the unexplained Nov-23/Nov-25 gaps. The cause is still unknown, so it needs the human to read session `session_015L32S8NeBGteszEBYX8s82`. Tracked as **N3** (new, MODERATE).
- Week of 2026-12-07: book 100% cash. Portfolio 0.00% vs SPY −3.13% (+3.13 pts), or −2.68% on a Mon-open basis (+2.68 pts). Regime BEAR all week. PEAD health **−2.605%** (n=210), improving from −3.234%, so ELEVATED_BAR stays on. 0 plannable names. Watchlist adds: S, FIVE, AVAV (pending_review).
- **Cash-drag tally across six weeks:** +2.0 / −2.6 / +8.4 / (−0.6 to −5.5) / (+0.1 to +0.5) / (+2.7 to +3.1). **Net ≈ +10 to +16 pts in favour of cash.** That is two-sided, but so far net positive, so it weakens the urgency of M7 (adding a SPY sleeve would have *lost* money over this stretch). This is still entangled with N1.
- Carry-forwards re-checked this run: `portfolio.md` = **556,540 bytes** (up from 537,163, about +19KB/week). The three routine files still say "11%": `pre_market.md:99`, `market_open.md:19`, `weekly_review.md:32`. `CHRONIC_WATCH` in pre_market.md = 0. watchlist `pending_review` mentions = 30. `pead_health.md` is fresh (computed 2026-12-06) and still has `health_threshold_pct: 0.0`. `backtesting/data_cache/` holds only `.gitkeep`.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | No new test period. It would change nothing at −2.605% health |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested |
| N2 — per-position cap for high-ATR names | 0 | MODERATE; not backtested |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script (human to commission) |
| S8 — execution micro-gates | 0 | Needs intraday-bar backtest tooling (none exists) |
| All others | 0 | Procedural, or can't be backtested on daily bars |

**No formal backtest was run this cycle.** As last week, every STRONG item falls into one of these groups: procedural or configuration (N1, S9, K1, M5, M6, S7, S2), needs missing tooling (S8, M7), EXHAUSTED (S3-V2), or already OOS-tested with no new period since (S1).

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan (it correctly flagged AVGO, MRVL, and DELL this week), S7b PEAD-stall Discord alert, immediate stop after fill, ELEVATED_BAR selection filter (it correctly dropped ADBE, SNPS, ULTA, MU, DE, and CPRT this week).

### 🔴 STRONG
- **N1 — Scheduler DST/UTC cron drift. NOT APPLIED. Flagged 9 weeks.** Human applies this; this routine does not, and it changed no scheduled task. **Recommend (unchanged):** re-schedule with ET-anchored crons: market_open `CRON_TZ=America/New_York 50 9 * * 1-5` (or `35 9`), pre_market `CRON_TZ=America/New_York 0 8 * * 1-5`, midday `CRON_TZ=America/New_York 0 12 * * 1-5`, market_close `CRON_TZ=America/New_York 45 15 * * 1-5`, weekly_review `CRON_TZ=America/New_York 30 16 * * 5`, strategy_review `CRON_TZ=America/New_York 0 10 * * 6`. portfolio_advisor (`0 11 * * 2,3,4`) has drifted too: it now fires at 06:00 ET instead of 07:00. Its routine text also says Mon/Wed/Fri while the cron says Tue/Wed/Thu. That is cosmetic, but worth fixing in the same pass. **Avoid the pure-UTC "+1h" fix** because it breaks on 2027-03-14. Also: (b) add a LOUD skip alert when market_open sees a closed clock on a non-holiday weekday. **Urgency: high.** Monday's fire will skip again.
- **S8 — Execution micro-gates vs momentum leaders (17+ weeks).** REGN has now aged out of the signal window: it was planned forever and never entered, which is the failure mode this item predicts. Most of that defer history was caused by N1. Option (c), a defer-count→drop rule, needs no backtest. Options (a) and (b) need intraday tooling. No wording is endorsed. Re-assess once N1 is fixed.
- **M7 — Cash-drag / core sleeve (11 weeks; six weeks of two-sided evidence).** The six-week net is about **+10 to +16 pts for cash**, so a SPY sleeve would have hurt over this window. The evidence is now mixed-to-against, and much of it is an N1 artifact. Keep STRONG on flag count only. Commission the sleeve+PEAD backtest (2022-2024 in-sample; 2025 and 2026 YTD out-of-sample; SPY buy-and-hold benchmark) before deciding. No wording is endorsed.
- **S9 — Sizing text 11% vs 20% (21+ weeks).** Three routine files still say 11%: `routines/pre_market.md:99`, `routines/market_open.md:19`, and `routines/weekly_review.md:32`. Human applies this.
- **M6 — `portfolio.md` rotation.** Now **~557KB**, growing ~19KB/week, and it exceeds single-read limits. Archive the embedded audit comments with human sign-off. Also backfill `commit_sha <pending>` on the VRT rows.
- **K1/W2 — `pending_review` backlog (~30 names; S, FIVE, and AVAV added this week; human triage).**
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported but not applied. It has no effect at −2.605% health. Hold. It becomes relevant if health recovers into the −1% to 0% band.
- **M5** Universe screen-source gap · **S7** Harden `compute_pead_health.py` (overlay fresh) · **S2** `CHRONIC_WATCH` (moot while flat).

### 🟡 MODERATE (not backtested)
- **N3 (NEW) — Intermittent silent pre_market no-commit runs (Nov-23, Nov-25, Dec-11).** The Dec-11 run fired at 07:14 ET, reported SUCCEEDED, ran ~2.6 min, and left no commit. That rules out DST. Promote if it recurs. Needed evidence: the human reads that session's transcript to find the exit path, and the fix is likely a missing commit/Discord on an early-exit branch.
- **N2 — High-ATR name sizing cap (2 weeks; not re-flagged).** Promote on a third flagged week or a commissioned backtest.
- **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot at 0/8) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED (2026-06-25).
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**
- **Market_close early-fire defect:** folded into N1 (same root cause).

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | UTC cron drift: market_open fires 08:50 ET and skips. **Still unfixed** | 🔴 STRONG | Human re-schedules all tasks with `CRON_TZ=America/New_York` before Mon Dec-14 |
| 2 | S8 | Micro-gates / defer-count→drop | 🔴 STRONG | Re-assess after N1 |
| 3 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 4 | M6 | portfolio.md archive (557KB) | 🔴 STRONG | Human sign-off |
| 5 | K1 | pending_review backlog (~30) | 🔴 STRONG (human action) | Triage pass |
| 6 | M7 | Cash-drag / core sleeve | 🔴 STRONG (evidence now mixed: net +10–16 pts for cash) | Commission backtest before deciding |
| 7 | M5 | Universe screen-source gap | 🔴 STRONG | Fix screen source |
| 8 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 9 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 10 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | No effect at −2.6% health; hold |
| 11 | N3 | Silent pre_market no-commit runs | 🟡 NEW | Human reads the Dec-11 session |
| 12 | N2 | High-ATR name sizing cap | 🟡 | Wait for evidence |
| 13–16 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md`, any live routine file, or any scheduled task.*

---

## 2026-12-19 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-12-14 (one new entry since the 2026-12-12 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. `/v2/orders?status=open` = []. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- **🔑 NEW ROOT CAUSE for the funnel starvation (M5): the universe liquidity filter runs on the IEX feed, which carries only ~3–7% of consolidated volume.** `scripts/universe_refresh_run.py` (lines ~222 and ~1006) applies `avg_dv < 20_000_000` to `feed=iex` bars. strategy.md's "$20M/day" is meant as real (consolidated) dollar volume, but on IEX it acts like a ~$300M–$700M consolidated bar. Evidence, checked read-only this run over the same 20-session window the Dec-13 screen used (to Dec-12):

  | Ticker | IEX 20d ADV | SIP (consolidated) 20d ADV | Dec-13 screen |
  |---|---:|---:|---|
  | JBL (S&P 500, in `scripts/sp500_source.csv`) | $17.6M | $265M | **Rejected** (the +22.5% beat that cleared the bar this week) |
  | AVAV | $7.0M | $200M | Rejected |
  | SAIC | $6.7M | $90M | Rejected |
  | AAPL (reference) | $454M | $14.8B | Passed (IEX ≈ 3.1% of SIP) |

  This explains the screen result `273 passed / 1221 rejected; large=262, mid=11, small=0`. The S&P 400 and S&P 600 are almost entirely filtered out. The S&P 500 loses liquid names like JBL. SIP daily bars are reachable with this account's keys (historical data, not real-time), so the fix is a one-word feed change (`iex` → `sip`) plus an end date before the current day. **Human applies this; this routine edited no script or routine file.** This upgrades M5 from "screen-source gap" to a diagnosed defect, and it is the best single lever on the 0-entry streak besides N1.
- **🚨 N1 is still NOT fixed. This is the third review since the diagnosis.** A read-only listing of the scheduled tasks shows every trading task still has `updated_at` 2026-10-15. market_open is still `50 13 * * 1-5`, with its last fire at Fri Dec-18 13:50Z (08:50 ET), SUCCEEDED in 90 s, and no commit. **Next fire is Mon Dec-21 13:50Z, which will skip again.** The outage is now in its **seventh** week.
- **N3 recurred, so it is promoted to STRONG.** pre_market left no commit on **Wed Dec-16**, the fourth instance after Nov-23, Nov-25, and Dec-11, across three distinct weeks. The pre_market cron (`0 12`, 07:00 ET) fires well before the open, so DST does not explain it. The weekly_review's attribution to "the same DST family" is not supported. The cause is still unknown, and the human needs to read the Dec-16 pre_market session.
- **Correction to the cash-drag tally in the 2026-12-12 entry.** That entry said the six-week net was "+10 to +16 pts for cash"; the correct sum was **+5.1 to +10.8**. With this week's −2.8 to −3.1, the **seven-week net is about +2.0 to +8.0 pts in favour of cash**. The evidence is close to neutral and still mostly an N1 / M5 artifact.
- Week of 2026-12-14: book 100% cash. Portfolio 0.00% vs SPY +3.11% (−3.11 pts). Regime BEAR all week. PEAD health **−2.014%** (n=284), still improving (−3.23 → −2.61 → −2.01), so ELEVATED_BAR stays on. 0 plannable names. Watchlist adds: SAIC, CHWY, JBL.
- Carry-forwards re-checked this run: `portfolio.md` = **580,292 bytes** (up ~24KB). The three routine files still say "11%": `pre_market.md:99`, `market_open.md:19`, `weekly_review.md:32`. `CHRONIC_WATCH` = 0. watchlist `pending_review` mentions = 33. `pead_health.md` is fresh (computed 2026-12-13) and still `health_threshold_pct: 0.0`. `backtesting/data_cache/` holds only `.gitkeep`.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | 1 (2026-06-30, OOS-supported, not applied) | No new test period. No effect at −2.014% health |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested |
| M5 — IEX→SIP liquidity feed | 0 | Data-correctness fix to match strategy.md's stated rule, not a rule change. No backtest needed (the backtests already ran on a wider universe) |
| N2 — high-ATR sizing cap | 0 | MODERATE |
| M7 — cash-drag / SPY sleeve | 0 | Needs a purpose-built script |
| S8 — execution micro-gates | 0 | Needs intraday tooling |
| All others | 0 | Procedural, or can't be backtested on daily bars |

**No formal backtest was run this cycle.** Every STRONG item is procedural or configuration (N1, N3, M5, S9, K1, M6, S7, S2), needs missing tooling (S8, M7), is EXHAUSTED (S3-V2), or was already OOS-tested with no new period since (S1).

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS export-control scan (it flagged DELL, AVGO, MRVL, and NVDA), S7b PEAD-stall alert, immediate stop after fill, ELEVATED_BAR selection filter (it dropped ORCL, MU, NKE, CTAS, ADBE, COST, SNPS, and ULTA this week).

### 🔴 STRONG
- **N1 — Scheduler DST/UTC cron drift. NOT APPLIED. Flagged 10 weeks.** Human applies this; this routine changed no scheduled task. **Recommend (unchanged):** market_open `CRON_TZ=America/New_York 50 9 * * 1-5` (or `35 9`), pre_market `CRON_TZ=America/New_York 0 8 * * 1-5`, midday `CRON_TZ=America/New_York 0 12 * * 1-5`, market_close `CRON_TZ=America/New_York 45 15 * * 1-5`, weekly_review `CRON_TZ=America/New_York 30 16 * * 5`, strategy_review `CRON_TZ=America/New_York 0 10 * * 6`, portfolio_advisor `CRON_TZ=America/New_York 0 7 * * 2,3,4`. Avoid a pure-UTC +1h shift, because it breaks on 2027-03-14. Also add a LOUD skip alert in market_open. **Urgency: high.** Mon Dec-21 will skip.
- **M5 — Universe liquidity filter on IEX feed (UPGRADED: root cause found).** Recommended change, human applies: in `scripts/universe_refresh_run.py` (and `scripts/universe_refresh.py`), switch the ADV bars from `feed=iex` to `feed=sip`, ending the window at the prior session's close, and keep `MIN_ADV_20D = 20_000_000` unchanged. That makes the code match strategy.md as written, so strategy.md needs no edit. Update the "(IEX feed)" text in `routines/universe_refresh.md` step 2 to match. Expected effect: universe goes from ~273 names to most of the ~1,500. JBL, AVAV, SAIC and most S&P 400/600 names become screenable. **Caveat for the human:** a wider universe means more candidates reach the >20% ELEVATED_BAR. The bar and caps stay as they are, but expect pre_market to do more work.
- **N3 — Silent pre_market no-commit runs (PROMOTED: Nov-23, Nov-25, Dec-11, Dec-16; 3 distinct weeks).** This is not DST. The human reads the Dec-16 pre_market session to find the early-exit path. The likely fix is to require a commit or Discord post on every exit branch.
- **S8 — Execution micro-gates vs momentum leaders (18+ weeks).** Moot until N1 is fixed. Option (c), defer-count→drop, needs no backtest. No wording is endorsed.
- **S9 — Sizing text 11% vs 20% (22+ weeks).** Three routine files: `pre_market.md:99`, `market_open.md:19`, `weekly_review.md:32`. Human edit.
- **M6 — `portfolio.md` rotation (~580KB, +~24KB/week).** Archive the audit comments with human sign-off. Backfill the VRT `commit_sha <pending>`.
- **K1/W2 — `pending_review` backlog (~33 mentions; SAIC, CHWY, and JBL added this week).** Partly self-resolving: if M5 is applied, JBL and SAIC re-enter through the universe.
- **M7 — Cash-drag / core sleeve (12 weeks).** Seven-week net is about +2 to +8 pts for cash (corrected), so the evidence is near neutral. Commission the sleeve+PEAD backtest before deciding. No wording is endorsed.
- **S1 — ELEVATED_BAR threshold −1.0%.** OOS-supported but not applied. Health is −2.01% and improving about +0.6 pts/week; at that pace the −1% to 0% band arrives in about 2 weeks. **Worth deciding now.**
- **S7** Harden `compute_pead_health.py` (overlay fresh) · **S2** `CHRONIC_WATCH` (moot while flat).

### 🟡 MODERATE (not backtested)
- **N2** High-ATR name sizing cap (2 weeks; not re-flagged).
- **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED.
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**
- **Market_close early-fire:** folded into N1.

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | UTC cron drift: market_open skips every day. **Still unfixed** | 🔴 STRONG | Re-schedule all tasks with `CRON_TZ=America/New_York` before Mon Dec-21 |
| 2 | M5 | Universe ADV filter on IEX (JBL $17.6M IEX vs $265M SIP) | 🔴 STRONG (root cause NEW) | `feed=iex` → `feed=sip` in universe_refresh scripts before Sun Dec-20 refresh |
| 3 | N3 | Silent pre_market no-commit runs (4 instances) | 🔴 STRONG (promoted) | Read the Dec-16 session; harden the exit paths |
| 4 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 STRONG (OOS-supported) | Decide now; health is near the band |
| 5 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 6 | M6 | portfolio.md archive (580KB) | 🔴 STRONG | Human sign-off |
| 7 | K1 | pending_review backlog (~33) | 🔴 STRONG | Triage; partly resolved by M5 |
| 8 | S8 | Micro-gates / defer-count→drop | 🔴 STRONG | After N1 |
| 9 | M7 | Cash-drag / core sleeve | 🔴 STRONG (evidence near neutral) | Commission backtest |
| 10 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 11 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 12 | N2 | High-ATR sizing cap | 🟡 | Wait |
| 13–16 | M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md`, any live routine file, any script, or any scheduled task.*


---

## 2026-12-26 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-12-21 (one new entry since the 2026-12-19 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- **🔁 S1 endorsement WITHDRAWN after a retest on new data.** Every review since 2026-06-30 has carried S1 (ELEVATED_BAR threshold 0% → −1.0%) as "OOS-supported", and last week's said to decide it now. Two things were wrong. (1) The June out-of-sample result was "identical" only because **no trade fell in the −1% to 0% band** in 2025 or 2026, so it tested nothing. (2) Later reviews said there was no new test period, but Jun-5 → Dec-24 2026 was available. With that data added, S1 does not hold out-of-sample. Details below.
- **⚠️ The strategy itself has lost money in 2026 in backtest.** Enhanced set, ungated: 60 trades in 2026, 31.7% win, −1.51% avg, PF 0.66. For Jun-5 → Dec-24 alone: 30 trades, 26.7% win, −2.44% avg, PF 0.46 (SPY −1.4% over that span, +9.6% for 2026 to date). This matters for N1 and M5: fixing them restores execution and widens the funnel for a signal that is currently losing. They are still defects worth fixing, but they should not be expected to recover the cash drag.
- **Correction to the week-of-2026-12-21 lessons entry: JBL probably would NOT have filled.** That entry says JBL "WOULD have filled had market_open fired" because it traded below the plan limit. It did not apply `market_open.md` Gate 6e, which needs price **above** the 09:30–09:45 opening-range high (ORH) at 09:50 ET. Checked read-only against Alpaca 1-min and 5-min bars:

  | Date | ORH (IEX / SIP) | Price at 09:50 (IEX / SIP close) | Gate 6e |
  |---|---|---|---|
  | Dec-23 | $298.55 / $299.09 | $298.40 / $298.38 | Defer, narrowly (IEX printed $299.13 at 09:49) |
  | Dec-24 | $304.23 / $304.23 | $303.18 at 09:51 / $302.66 | Defer |

  The 21-EMA and OR-width gates both passed. Dec-23 is close enough that the exact run second matters. JBL closed at $300.94 on Dec-24, so even a Dec-23 fill near $299 would be up only about $120 on 62 shares. The outage is real and did leave a live plan unprocessed twice, but the claimed trade loss is not established.
- **🚨 N1 still NOT fixed (fourth review since diagnosis).** The scheduled-task listing shows market_open still on `50 13 * * 1-5` with `updated_at` 2026-10-15. **Next fire is Mon Dec-28 13:50Z = 08:50 ET, which will skip.** Zero `market_open` commits for an eighth week.
- **M5 still NOT applied.** Both universe scripts still use `feed=iex`. The Dec-20 rebuild passed 283 of 1,500 (large 270, mid 13, **small 0**). JBL got in this time at $23.8M IEX ADV, helped by earnings-week volume, so its presence is not evidence of a fix.
- **NEW M8 — the two SPY 200MA readings use different price series.** `pead_health.md` uses dividend-adjusted closes. The Alpaca URL in `strategy.md` has no `adjustment` parameter, so pre_market gets raw closes and an average about $4 higher. At the Dec-23 close ($734.4) the adjusted MA was $732.5 (BULL) and the raw MA was $736.7 (BEAR), so the Dec-24 plan ran BEAR on a day the adjusted series read BULL. It had no effect on the plan because ELEVATED_BAR kept the same bar and cap. At the Dec-24 close ($740.2) both read BULL ($732.9 adjusted, $737.0 raw).
- **Regime outlook.** If SPY holds, Sunday's refresh will read BULL. Realized health recomputes to about −1.7% as of Dec-25, so ELEVATED_BAR should stay on and the >20% bar and cap of 2 would not change.
- Week of 2026-12-21: portfolio 0.00% vs SPY +1.76% (−1.76 pts). Eight-week cash-vs-SPY net is about **+0.2 to +6.8 pts in favour of cash**.
- N3 did not recur: pre_market committed on all four trading days.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| S1 — ELEVATED_BAR threshold −1.0% | **2** (2026-06-30 "supported" but with an empty OOS band; **2026-12-26 NOT SUPPORTED**) | **Do not re-test on data through 2026-12-24.** Needs a materially larger new band sample |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review.** Not re-tested |
| M5 — IEX→SIP liquidity feed | 0 | Data-correctness fix, not a rule change |
| N2, M7, S8 | 0 | N2 MODERATE; M7 and S8 need purpose-built tooling |
| All others | 0 | Procedural or configuration |

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan (ran on JBL), S5 BIS scan (ran on JBL), S7b PEAD-stall alert, immediate stop after fill, ELEVATED_BAR selection filter.

### 🔴 STRONG

#### S1 — ELEVATED_BAR threshold −1.0% (BACKTESTED this cycle: ❌ NOT SUPPORTED out-of-sample)

Single change, −1.0% vs the live 0.0%; no other variant was tried. Enhanced trade set, gate applied as a block (same method as 2026-06-30).

| Period | 0.0% (baseline) | −1.0% (proposed) | Trades in the −1% to 0% band | SPY |
|---|---|---|---|---:|
| 2022–2024 (in-sample) | n=139, 59.0% win, +1.77%, PF 1.69 | n=157, 58.0%, +1.89%, PF 1.72 | n=18, +2.83%, PF 1.95 | +28.2% |
| 2025 (OOS) | n=42, 52.4%, +2.14%, PF 1.72 | identical | **n=0** | +18.0% |
| 2026 to Dec-24 (OOS) | n=30, 23.3%, −0.96%, PF 0.75 | n=39, 25.6%, **−1.18%, PF 0.72** | n=9, 33.3%, −1.89%, PF 0.66 | +9.6% |
| *of which new: Jun-5 → Dec-24* | n=19, 26.3%, −2.15%, PF 0.41 | n=28, 28.6%, −2.07%, PF 0.52 | same 9 trades | −1.4% |

- **Live-style check.** ELEVATED_BAR raises the surprise bar to >20% rather than blocking. Modelled that way, 2026 is −2.24% / PF 0.54 at 0.0% and −2.36% / PF 0.52 at −1.0%. Same direction.
- **Verdict.** The gain is in-sample only. The one out-of-sample period with any trades in the band got slightly worse, and those trades lost money. The new-data slice on its own is mixed (avg and PF slightly better, still clearly negative). With n=9 this is weak evidence *against* S1, but there is no out-of-sample evidence *for* it, which is what the bar requires. **Keep `HEALTH_THRESHOLD = 0.0`. No wording is endorsed, and the 2026-06-30 wording is withdrawn.**
- **Method.** 2022–2025 from the committed `backtest_signal_health_candidates.csv`. 2026 was refetched from yfinance (S&P 500, 2,090 EPS-beat trades from Sep-2025, 0 tickers missing) using the unmodified engine in `backtest_pead_2026_ytd.py`. Checks: the in-sample rows match the 2026-06-30 table exactly, and health as of Dec-20 recomputes to −1.74% vs −1.754% live.
- **Limits.** Today's S&P 500 membership is applied to the past. The guidance, news and opening-range filters are not modelled. The old CSV's Jan–Jun 2026 rows marked unfinished trades at Jun-4 (ungated avg +1.44%); refetched with real exits, that slice is −0.58%, so earlier 2026 YTD figures were flattered.
- **Side observation, not a proposal.** On all EPS beats since Jun-5, entries made while health was ≥0 did *worst* (n=489, −1.05% avg) and those below −1% did best (n=64, −0.10%). The overlay did not discriminate in this window, which fits its documented lag at regime turns.

#### Other STRONG items (not backtestable: configuration, procedure, or missing tooling)
- **N1 — Scheduler DST/UTC cron drift. NOT APPLIED. Flagged 11 weeks.** Human applies this; this routine changed no scheduled task. **Recommend (unchanged):** market_open `CRON_TZ=America/New_York 50 9 * * 1-5`, midday `CRON_TZ=America/New_York 0 12 * * 1-5`, market_close `CRON_TZ=America/New_York 45 15 * * 1-5` (or after 16:00 for official closes), pre_market `CRON_TZ=America/New_York 0 8 * * 1-5`, weekly_review `CRON_TZ=America/New_York 30 16 * * 5`, strategy_review `CRON_TZ=America/New_York 0 10 * * 6`, portfolio_advisor `CRON_TZ=America/New_York 0 7 * * 2,3,4`. Pair it with a loud alert when `plan.md` has live rows and market_open leaves no commit. **Before applying, note that this turns live paper entries back on while 2026 backtest results are negative.**
- **M5 — Universe liquidity filter on the IEX feed. NOT APPLIED.** `feed=iex` → `feed=sip` in `scripts/universe_refresh_run.py:222` and `scripts/universe_refresh.py:167`, window ending at the prior close, `MIN_ADV_20D` unchanged. Next refresh: Sun Dec-27 22:00Z.
- **N3 — Silent pre_market no-commit runs.** No recurrence. The Dec-16 session is still unread. Require a commit or Discord post on every exit branch.
- **S9 — Sizing text 11% vs 20% (23+ weeks).** `pre_market.md:99`, `market_open.md:19`, `weekly_review.md:32`. The JBL plan had to override the stale text, so this now touches live orders.
- **S8 — Execution micro-gates.** JBL adds two likely ORH deferrals to the pattern. Still needs intraday tooling to test. No wording is endorsed.
- **M7 — Cash-drag / core sleeve (13 weeks).** Eight-week evidence is near neutral. Commission a sleeve+PEAD backtest before deciding.
- **M6 — `portfolio.md` rotation (602KB, +~22KB this week).** Human sign-off; backfill the VRT `commit_sha <pending>`.
- **K1/W2 — `pending_review` backlog (~33 mentions).** JBL, DKS and FIVE rows are redundant now that those names are in the universe.
- **S7** Harden `compute_pead_health.py` (overlay fresh) · **S2** `CHRONIC_WATCH` (moot while flat).

### 🟡 MODERATE (not backtested)
- **M8 (NEW, 1 week) — Use one price series for the 200MA regime gate.** The backtests that justified the gate used adjusted closes, so the consistent fix would be `adjustment=all` on the Alpaca call. It would be promoted if the mismatch changes an actual entry decision.
- **M9 (NEW, 1 week) — Let midday act as an execution fallback for an unprocessed plan.** From the 2026-12-21 lessons. The alert half belongs with N1. The order-placing half is not recommended: it needs a scope change, it would bypass the 09:50 opening-range check, and fixing N1 removes the need.
- **N2** High-ATR sizing cap (2 weeks; not re-flagged) · **M1** Orphan stop queue · **M2** Max concurrent 8→10 (moot) · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **W1** Trailing-stop pre-alert at +8%: superseded.
- **S3-V1** ATR stop tighter/capped: REJECTED.
- **S3-V2** ATR stop wider/uncapped: **EXHAUSTED — needs new data or manual review.**
- **Market_close early-fire:** folded into N1.
- **S1** moves here from next cycle unless new evidence appears.

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | UTC cron drift: market_open skips every day. **Still unfixed** | 🔴 STRONG | Decide before Mon Dec-28: re-schedule with `CRON_TZ=America/New_York`, or pause entries on purpose |
| 2 | M5 | Universe ADV filter on IEX | 🔴 STRONG | `iex` → `sip` |
| 3 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 4 | N3 | Silent pre_market runs | 🔴 STRONG | Read the Dec-16 session; harden exits |
| 5 | M6 | portfolio.md archive (602KB) | 🔴 STRONG | Human sign-off |
| 6 | K1 | pending_review backlog | 🔴 STRONG | Triage; clear JBL/DKS/FIVE |
| 7 | S8 | Micro-gates / defer-count→drop | 🔴 STRONG | After N1 |
| 8 | M7 | Cash-drag / core sleeve | 🔴 STRONG (near neutral) | Commission backtest |
| 9 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 10 | S2 | CHRONIC_WATCH | 🔴 STRONG | Implement |
| 11 | S1 | ELEVATED_BAR threshold −1.0% | 🔴 → ⚪ **NOT SUPPORTED** | **Do not apply. Keep 0.0** |
| 12–13 | M8, M9 | 200MA series mismatch; midday fallback | 🟡 NEW | Wait |
| 14–18 | N2, M1–M4 | | 🟡 | Unchanged |
| — | W1, S3-V1, S3-V2 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md`, any live routine file, any script, or any scheduled task.*

## 2027-01-02 — Weekly Strategy Review

*Source: `memory/lessons.md` through the week of 2026-12-28 (one new entry since the 2026-12-26 review). `memory/strategy.md` read fresh and unchanged (`DRY_RUN: false`). Read-only reconciliation: Alpaca `/v2/positions` = [] vs `portfolio.md` FLAT (0 live rows) → PASS. Equity $94,946.98, 100% cash, account ACTIVE.*

### What's new this cycle
- **M7 (hold idle cash in SPY) was finally backtested, after 13 weeks on the list: not endorsed.** It raised total return in all three periods, but only by adding market exposure. Drawdown got deeper in all three, and the combined book still lost to plain SPY in two of three. Details below.
- **⚠️ The more important result is the baseline.** The live rules run as a real portfolio (20% size, all caps, T-bill interest) returned **−7.7% in 2026 vs SPY +6.6%**, and +4.0% over 2022–2024 vs SPY +28.5%. 2025 was the exception at +16.3%, level with SPY's +17.0% at less than half the drawdown.
- **Correction: earlier reviews missed finished research sitting on unmerged branches.** Since October this log has said M7 "needs a purpose-built script". A validated portfolio engine has been on `claude/pead-portfolio-sim` since 2026-10-15. Other relevant branches:

  | Branch | Finding | Affects |
  |---|---|---|
  | `claude/pead-portfolio-sim` | At 20% size the 8-slot cap never binds; the cash floor and sector cap do. The volume/RS/52-week-high filters did not beat "EPS ≥15% only" in both periods | M2, M7 |
  | `claude/project-thread-bpcb4z` | EPS ≥15% beats matched random stocks (+0.77 pp per trade 2022–2024, +1.08 pp 2025). The full live filter set is not statistically separable from random in 2025 or 2026 | Entry rules |
  | `claude/elevated-bar-backtest-5dnfgc` | A separate S1 test on 2026-07-08: threshold nearly inert, none recommended | S1 (count was one short) |
  | `claude/hard-stop-outcome-audit-1257xb` | Early exit for never-worked positions: 0 of 9 variants improved out-of-sample | S2 |

- **⚠️ The BULL flip has already reversed.** The week's lessons entry asks whether the BULL regime will widen the funnel. SPY closed Dec-31 at $723.4, below its 200MA on both price series ($734.3 adjusted, $738.3 raw). The `strategy.md` gate therefore reads **BEAR** for Monday's pre_market, and Sunday's refresh should agree. The Dec-31 plan logged BULL from the cached Dec-27 reading and called the live one "borderline noise", although the Dec-30 close was already below both averages. No decision changed, because ELEVATED_BAR applies the same >20% bar and cap of 2.
- **ELEVATED_BAR should stay on.** Realized health recomputes to about −1.8% as of Jan-1 (n=387). Check: the same calculation gives −1.864% for Dec-27 vs −1.855% live.
- **🚨 N1 still NOT fixed (fifth review since diagnosis, ninth week with no `market_open` commit).** The task is still `50 13 * * 1-5`, `updated_at` 2026-10-15. **Next fire is Mon Jan-4 13:50Z = 08:50 ET, which will skip.** No live plan was lost this week (all plans were empty).
- **Correction to the lessons entry's suggested fix.** It proposes ~14:35 UTC (09:35 ET). That is too early: `market_open.md` Gate 6 needs the completed 09:30–09:45 range and is written for 09:50 ET. Any fixed UTC time also breaks again when DST starts on 2027-03-14. Use `CRON_TZ=America/New_York`.
- **Midday left no commit on Thu Dec-31** (the other three sessions did). Cause not checked; no effect on a flat book. Tracked under N3.
- **M5 still NOT applied.** Dec-27 rebuild: 262 passed, 1,267 rejected (large 252, mid 10, **small 0**).
- Week of 2026-12-28: portfolio 0.00% vs SPY −2.30% (+2.3 pts). Nine-week cash-vs-SPY net is about **+2.3 to +9.1 pts in favour of cash**.

### Anti-overfitting counters (Gate 3)

| Proposal | Times backtested | Status |
|----------|-----------------:|--------|
| M7 — idle cash in SPY | **1** (2027-01-02) **NOT ENDORSED** | Do not re-test on data through 2026-12-31, including other sleeve sizes or ETFs |
| S1 — ELEVATED_BAR threshold −1.0% | **3** (2026-06-30, 2026-07-08 on a branch, 2026-12-26 NOT SUPPORTED) | **EXHAUSTED — needs new data or manual review** |
| S2 — never-worked positions, as an exit rule | **1** (2026-07-08, 9 variants on a branch) REJECTED | The monitoring-only flag was never a return claim |
| S3-V1 — ATR stop tighter/capped | 1 (2026-06-25) REJECTED | Not re-tested |
| S3-V2 — ATR stop wider/uncapped | 2 (2026-07-04, 2026-07-08) | **EXHAUSTED — needs new data or manual review** |
| All others | 0 | Procedural, configuration, or missing intraday tooling (S8) |

### ✅ Already implemented
Same-day weekly-slot cap, macro deferral rule, partial profit-lock at +10%, 20% position cap in strategy.md, SPY 200MA regime gate, opening-range entry filter, S4 EDGAR shelf scan, S5 BIS scan, S7b PEAD-stall alert, immediate stop after fill, ELEVATED_BAR selection filter.

### 🔴 STRONG

#### M7 — Hold idle cash in SPY (BACKTESTED this cycle: ❌ NOT ENDORSED)

One variant, fixed before running: all cash above the 10% floor sits in SPY and is sold to fund entries. The baseline holds the same cash in T-bills. Everything else is identical: live entry bar, 20% size, 30% sector cap, weekly caps, ELEVATED_BAR rebuilt from past data, 5 bp per side.

| Period | Baseline: total / Sharpe / max DD | With SPY sleeve: total / Sharpe / max DD | SPY: total / Sharpe / max DD |
|---|---|---|---|
| 2022–2024 (in-sample) | +4.0% / 0.15 / −17.3% | +11.7% / 0.28 / −20.2% | +28.5% / 0.59 / −24.5% |
| 2025 (OOS) | +16.3% / 1.64 / −8.2% | +23.2% / 1.24 / −19.6% | +17.0% / 0.92 / −18.8% |
| 2026 full year (OOS) | −7.7% / −0.61 / −17.7% | −6.4% / −0.38 / −19.4% | +6.6% / 0.40 / −11.6% |
| *of which Jun-5 → Dec-31, started flat* | −10.3% / −1.78 / −10.3% | −12.8% / −1.60 / −15.9% | −3.1% / −0.31 / −11.6% |

Trade-level results, essentially the same for both arms:

| Period | Trades | Win rate | Avg return | Profit factor |
|---|---:|---:|---:|---:|
| 2022–2024 | 69 | 44.9% | −0.37% | 0.89 |
| 2025 | 22 | 50.0% | +1.60% | 1.59 |
| 2026 | 30 | 26.7% | −2.12% | 0.60 |

- **Verdict.** Out-of-sample total return is higher in both years (+6.9 and +1.3 pts), but this is market exposure, not a better strategy. Beta rises from 0.15 to 0.87 in 2025 and from 0.31 to 0.75 in 2026. The 2025 Sharpe falls and its drawdown more than doubles. Fully invested, the book still trails SPY by 13 pts in 2026 and 17 pts over 2022–2024. It fails the beat-the-benchmark bar, so **no `strategy.md` wording is endorsed.**
- **It would also need a rule change.** A sleeve of up to 90% in SPY breaches the 20% position cap.
- **What this says about cash drag.** Idle cash is not the main problem. In 2022–2024 and 2026 the stock picks trailed the index, so the open question is whether the entry rules work, not where to park the cash.
- **Method.** Engine and 2022–2025 candidates from `claude/pead-portfolio-sim`, with the sleeve added. The sleeve earns the overnight leg before entries and the intraday leg on what is left after them. 2026 was refetched from yfinance (S&P 500; 2,072 EPS beats entered Sep-15 2025 to Dec-24 2026). The script was not committed.
- **Checks.** With a zero sleeve return the engine reproduces the original exactly. With no trades, the sleeve alone returns +6.4% in 2026 vs SPY +6.6%. Using October's candidate list with the overlay off, Jan-1 → Jun-4 2026 gives +14.0% vs +14.3% published.
- **Limits.**
  - Results at 20% size are fragile. Refetched earnings data swapped 3 of 30 names for Jan–Jun 2026 and moved that slice from +14.0% to +8.7%.
  - There are only 22 to 30 trades per out-of-sample year.
  - Today's S&P 500 membership is applied to the past, and 8 tickers have no price history.
  - The bear-regime gate, sector-specific 20% EPS bars, guidance and news checks, and the opening-range filter are not modelled.
  - 2025 has been used in over a dozen tests and is no longer a clean holdout.
- **Side observation, not a proposal.** With ELEVATED_BAR switched off, the 2026 baseline loses 3.0% instead of 7.7%. October's simulation found the overlay cost return in 2025 but helped in 2022–2024 at this size. The evidence is mixed.

#### Other STRONG items (not backtestable: configuration, procedure, or missing tooling)
- **N1 — Scheduler DST/UTC cron drift. NOT APPLIED. Flagged 12 weeks.** Human applies this; this routine changed no scheduled task. **Recommend (unchanged):** market_open `CRON_TZ=America/New_York 50 9 * * 1-5`, midday `CRON_TZ=America/New_York 0 12 * * 1-5`, market_close `CRON_TZ=America/New_York 45 15 * * 1-5` (or after 16:00 for official closes), pre_market `CRON_TZ=America/New_York 0 8 * * 1-5`, weekly_review `CRON_TZ=America/New_York 30 16 * * 5`, strategy_review `CRON_TZ=America/New_York 0 10 * * 6`, portfolio_advisor `CRON_TZ=America/New_York 0 7 * * 2,3,4`. Pair it with a loud alert when `plan.md` has live rows and market_open leaves no commit. **Suggested order given the 2026 results:** set `DRY_RUN: true` first (human edit), then fix the schedule. That restores and tests execution without restarting entries on a signal that is currently losing.
- **M5 — Universe liquidity filter on the IEX feed. NOT APPLIED.** `feed=iex` → `feed=sip` in `scripts/universe_refresh_run.py:222` and `scripts/universe_refresh.py:167`, window ending at the prior close, `MIN_ADV_20D` unchanged. Next refresh: Sun Jan-3 22:00Z.
- **S9 — Sizing text 11% vs 20% (24+ weeks).** `pre_market.md:99`, `market_open.md:19`, `weekly_review.md:32`.
- **N3 — Silent no-commit runs.** Dec-16 pre_market and now Dec-31 midday. Require a commit or Discord post on every exit branch.
- **M6 — `portfolio.md` rotation (622KB, +~20KB this week).** Human sign-off; backfill the VRT `commit_sha <pending>`.
- **K1/W2 — `pending_review` backlog (33 lines).** Unchanged.
- **S8 — Execution micro-gates, including staggered entry.** Needs intraday tooling. No wording is endorsed.
- **S7** Harden `compute_pead_health.py` (overlay fresh, expires 2027-01-03).
- **S2 — `CHRONIC_WATCH` monitoring flag.** Keep as information only. Do not turn it into an exit rule: that version was tested and rejected.

### 🟡 MODERATE (not backtested)
- **M8 — Use one price series for the 200MA regime gate (2 weeks).** The two series disagreed again at the Dec-29 close ($736.3: adjusted MA $733.7 BULL, raw MA $737.8 BEAR). Related: pre_market should act on the live reading `strategy.md` requires, not the cached weekly one. It would be promoted if it changes an actual entry decision.
- **R1 (NEW) — Put the October and July research reports on `main`.** They are invisible to every routine from their branches, which is how M7 stalled. They need copying rather than merging, since the two October PEAD branches share no history with `main` in this clone.
- **M9** Midday as execution fallback: not recommended; fixing N1 removes the need · **N2** High-ATR sizing cap (2 weeks; not re-flagged) · **M1** Orphan stop queue · **M3** GTC stop behavior · **M4** Sizing-correction process (folds into S9).

### ⚪ WEAK / EXHAUSTED
- **M2** Max concurrent 8→10: moved here. At 20% size the slot cap rejected 0 candidates in any year tested; the 10% cash floor stops entries at about 4 to 5 positions.
- **M7** moves here from next cycle unless new evidence appears.
- **S1** threshold −1.0%: **EXHAUSTED**.
- **S3-V1** ATR stop tighter/capped: REJECTED. **S3-V2** wider/uncapped: **EXHAUSTED**.
- **W1** Trailing-stop pre-alert at +8%: superseded.

### Ranked summary

| Rank | ID | Proposal | Tier | Recommended action |
|-----:|----|----------|------|--------------------|
| 1 | N1 | UTC cron drift: market_open skips every day. **Still unfixed** | 🔴 STRONG | Set `DRY_RUN: true`, then re-schedule with `CRON_TZ=America/New_York` |
| 2 | M5 | Universe ADV filter on IEX | 🔴 STRONG | `iex` → `sip` |
| 3 | S9 | 11%→20% in 3 routine files | 🔴 STRONG | Human edit |
| 4 | N3 | Silent no-commit runs | 🔴 STRONG | Harden exits |
| 5 | M6 | portfolio.md archive (622KB) | 🔴 STRONG | Human sign-off |
| 6 | K1 | pending_review backlog | 🔴 STRONG | Triage |
| 7 | S8 | Micro-gates / staggered entry | 🔴 STRONG | After N1 |
| 8 | S7 | Harden compute_pead_health.py | 🔴 STRONG | Commit retry/alert |
| 9 | S2 | CHRONIC_WATCH, information only | 🔴 STRONG | Optional |
| 10 | M7 | Idle cash in SPY | 🔴 → ⚪ **NOT ENDORSED** | **Do not apply** |
| 11–12 | M8, R1 | 200MA series; research onto `main` | 🟡 | M8 wait; R1 human decision |
| 13–17 | M9, N2, M1, M3, M4 | | 🟡 | Unchanged |
| — | M2, S1, S3-V1, S3-V2, W1 | | ⚪ | No action |

*Recommendations only. This routine did not edit `memory/strategy.md`, any live routine file, any script, or any scheduled task.*
