# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-28 (pre_market)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No candidate cleared the ELEVATED_BAR >20%-all-sectors bar AND the momentum/drift confirmation legs. See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book is FLAT (0/8 positions) — no open positions to exit. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | Book FLAT — no stops to manage. |

## Notes

**Regime / posture (this session):**
- **PEAD signal-health posture: ELEVATED_BAR** (fresh — pead_health.md computed 2026-12-27, expires 2027-01-03). `realized_health_60d_pct = -1.855%`, `health_sample_n = 387`, `health_ok = false`. Overlay in force for THIS session: EPS-surprise threshold raised to **>20% for ALL sectors** and **max new positions capped at 2**. Overlay governs new entries only; tightens, never loosens.
- **SPY 200-day regime: BULL** (info from pead_health.md: SPY close 740.23 > 200MA 732.85). Enforced separately by strategy.md regime gate — bull, so no bear-regime new-position reduction; but ELEVATED_BAR still raises the bar (the bull-and-weak case).
- **DRY_RUN: false.** (This routine never trades regardless.)

**State:**
- Book FLAT (0/8 positions), equity $94,946.98, 100% cash. Reconciliation 0/0 PASS vs Alpaca (/v2/positions=[], no orphan open orders, account ACTIVE, trading_blocked=false). trade_log.md has 0 data rows → 0 buys this week (weekly cap irrelevant; cap is ≤2 under ELEVATED_BAR anyway).
- Universe cache fresh: 262 tickers, screened 2026-12-27, expires 2027-01-03. Watchlist: only **MRVL** is `status: active` (all other rows pending_review — human-only to activate, not tradeable).

**Candidate work (deep-research a–i run on shortlist; nothing qualified ≥6/10):**

Late-December catalyst desert: Q3 reporting wrapped in November (>30d stale now); Q4 season starts mid-January. The only fresh (Nov-28→Dec-28) universe reporters with a large beat are off-cycle names. Shortlist and verdicts:

- **JBL (Jabil, EMS / AI-infra; now in refreshed universe cache)** — Q1 FY27 (reported 2026-12-16 BMO). EPS surprise **+22.5%** (core $4.96 vs $4.05; +74% YoY); revenue ~$12.5B +51%; **FY27 core-EPS guide raised $17.55→$22.25**, revenue $44.5B→$50.4B, AI revenue +92% to $27.6B. Beat streak ~2–3q (Q2'26 +7.2%, Q3'26 +1.3%, Q1'27 +22.5%). Volume ratio **2.03x** (strong), earnings-day gap **+23%** (strong, +1). Verbatim call tone (bullish): "Core diluted EPS were $4.96, up 74% YoY and $0.96 above the midpoint of our guidance … upside driven primarily by AI-related demand." **Momentum/drift FAILS:** 52-wk high $427.19 on 2026-06-17 = **132 trading days ago (>90 → downrank)**, now −29.6% below it; post-earnings RS **−1.56% vs SPY** (6td; also −0.17% on 5td) — underperforming a +6% SPY tape and faded from its post-earnings peak ($313.15 on 12/18 → $300.92 on 12/24). **Analyst reaction mixed/cautious:** Baird DOWNGRADED outperform→neutral, PT $300 (= current price, no upside); Goldman cut $397→$385, Argus cut $475→$375 (both kept Buy); JPM raised $430→$440. **Insiders selling aggressively into the pop** (11 insiders sold $53.7M/12mo, Dec-20 "insiders cashing in"; only one $150K director buy) → −1 risk. Short interest ~3–4% of float (neutral). Regulatory scan: **shelf-reg = S-3ASR on file (Jul-2-2026) — routine WKSI automatic shelf, used for DEBT only (senior notes); no equity offering, company is a large net repurchaser ($699M this quarter) → NOT a dilution event**; **BIS = N/A** (contract manufacturer, not a chip designer; no entity-list/license news). Sector XLI +0.91% vs SPY 20d (neutral-positive). **Score ≈ 5/10** (signal 2 incl. insider-sell drag, momentum 1, confirmation 1, risk 1). Below ≥6. **DROP** — fundamentals excellent, but the PEAD drift is already not paying (negative RS, fading from peak) and ELEVATED_BAR demands high-conviction confirmation that JBL does not have.
- **FIVE (Five Below, Consumer Disc.; now in refreshed universe cache)** — Q3 (reported 2026-12-02 AMC). EPS surprise **+27.3%** ($1.55 vs $1.22), comps +15.9%, FY EPS guide raised $9.83–10.31→$10.57–10.81. **Drift catastrophically broken:** initial +4.2% gap (12/3) fully round-tripped — stock collapsed from $213.76 (12/3 close) to $171.25 now = **−19.9% vs SPY +0.1%** (−20% relative). Q4 comp guidance implies a sharp sequential slowdown (4–6% vs 15.9%); rev midpoint below Street. **DROP** (step f broken-drift; score well below 6).
- **CHWY (in universe)** — Q3 beat-and-raise but EPS surprise only **+5.4%** (far below the >20% ELEVATED_BAR bar; the move was guidance+buyback-driven, not an EPS-surprise PEAD setup). **DROP** (fails EPS bar).
- **MRVL (watchlist status=active — considered)** — Q3 FY26 (reported 2026-12-01): adj EPS $1.10 **in line** with estimates (NOT a >15%/>20% surprise); stock **slumped ~8%** post-print with multiple analyst PT cuts. Fails both the EPS-surprise bar and the positive-drift requirement. **DROP.**
- **MU (in universe)** — Q1 FY27 (reported 2026-12-17): EPS $39.93 vs ~$38.44 = **+3.9% surprise** (below bar); stock FELL 5–10% post-print on flat gross-margin guide. Semiconductor → BIS-sensitive. **DROP** (fails EPS bar + negative drift).
- **ORCL (in universe)** — reporting imminently (per premarket chatter, after today's close) → within the 3-day earnings-event window and no beat yet. **DROP** (event risk / step 4).
- **CCL (in universe)** — adj EPS roughly in-line to a cent short of the ~$0.25 consensus (beat only vs its own Sept guidance). **DROP** (fails EPS bar).

**Position sizing note (for reference, not used — 0 buys):** strategy.md "Max position size at entry = 20%"; pre_market.md step 5 parenthetical says "(currently 11%)". These conflict; strategy.md supersedes per CLAUDE.md. Moot today (no buys). Flagged for human to reconcile the routine text.

**Watchlist flags:** none this session. The compelling recent beats (JBL, FIVE, CHWY) are all now IN the refreshed universe cache (2026-12-27), so no non-universe/non-watchlist catalyst required a `pending_review` add.

**Bottom line:** 0 planned buys, 0 planned sells. Nothing cleared the ELEVATED_BAR >20%-all-sectors bar together with the momentum/drift confirmation legs. Per protocol, planning fewer (zero) buys rather than lowering the bar is the correct action on a weak-drift, catalyst-light day.
