# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-02 (pre_market ~07:20 ET)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No candidate cleared the >20% EPS bar (or an exempt-catalyst path with a positive reaction) + full a–i protocol under today's ELEVATED_BAR overlay. See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8 positions, 100% cash) — nothing to exit. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**Regime / overlay:**
- **PEAD signal-health: `ELEVATED_BAR`** (pead_health.md computed 2026-11-29, FRESH, expires 2026-12-06). `realized_health_60d_pct = -3.234%`, `health_sample_n = 180`, `health_ok = false`. → EPS-surprise bar raised to **>20% for ALL sectors**; max new positions capped at **2**. Overlay governs NEW entries only; never affects exits.
- **SPY 200-day regime: BULL (fresh check).** Live this run: SPY 2026-12-01 close **739.16 > 200d MA 733.87 (+0.72%)** — SPY recovered back above its 200MA on the late-Nov relief rally (was BEAR on the Nov-29 pead_health snapshot, spy_close 728.32 < 730.98). Bear-regime leg is therefore **inactive** today. This is the **"bull-and-weak" case** the routine describes (§1c): signal-health is weak even though SPY is bullish → the ELEVATED_BAR overlay still raises the bar and caps new positions at 2.
- **Net effective rules this session:** EPS surprise **>20% all sectors**, **max 2 new positions**. Macro-deferral MOOT (>20% already enforced).
- DRY_RUN: false. Equity **$94,946.98 (100% cash)**. Position size at entry per strategy.md = **20%** of equity (pre_market.md/market_open.md parenthetical "(currently 11%)" is a stale annotation — strategy.md is authoritative per CLAUDE.md; carried-forward human-doc flag).

**Gates:** /v2/clock is_open=false, next_open=2026-12-02T09:30 ET (today, not a holiday) → proceed. Reconciliation **0/0 PASS** (Alpaca /v2/positions=[] MATCHES portfolio.md FLAT — live table has 0 data rows, closed rows are inside HTML comments; /v2/orders?status=open=[] no orphan stops; account ACTIVE, trading_blocked=false, equity $94,946.98 = 100% cash, buying_power $379,787.92). Universe cache FRESH (308 tickers, screened 2026-11-29, expires 2026-12-06) → no re-screen. PEAD overlay FRESH (not stale).

**Candidates researched and DROPPED (plan not blank because candidates existed — reasons logged):**

1. **MRVL (Information Technology / semiconductor, ACTIVE watchlist — the only `status: active` watchlist name)** — reported Q3 FY2027 last night **2026-12-01 AMC** (now a fresh, in-window catalyst, no longer in the pre-report 3-day blackout). Results: non-GAAP diluted EPS **$1.11 vs ~$1.10 consensus = +0.9% surprise** (record revenue $3.155B, +52% YoY, roughly in line with the ~$3.15–3.157B consensus; Data Center growth accelerated to ~75%); Q4 FY27 guide $3.90B revenue / non-GAAP EPS $1.47 ± $0.09 (above consensus — a guidance raise). **DROPPED on three independent grounds:**
   - **EPS surprise +0.9% ≪ the >20% ELEVATED_BAR bar.** The only qualifying path would be the EPS-exempt guidance-raise/catalyst route — but that requires a confirming positive drift/reaction, which fails (next bullet).
   - **Negative post-earnings reaction (fails the PEAD drift premise):** MRVL is trading **~$148.34 pre-market Dec-2, DOWN ~3.5% from its Dec-1 close of $153.75** — shares slid after-hours as investors looked past strong results to concerns over the timing of Google AI-deal revenue and the custom-ASIC data-center outlook. A negative reaction on the print = "sell-the-news"; there is no positive drift to ride (step e/f/i.ii fail).
   - **Thesis overhang + sector flag:** the pending **$115B all-stock Lumentum acquisition** is dilutive (Marvell holders ~67% of combined co; close expected 1H-2028); and as a semiconductor MRVL carries **step-h.ii BIS export-control exposure** (the new BIS "Remote Access to Advanced Semiconductors" interim rule issued 2026-11-16 that forced the DELL drop). Cannot score ≥6 → DROP. (Logged to research_log.md as a watchlist ticker considered.)

2. **REGN (Health Care, universe)** — the recurring late-November candidate (12+ consecutive market_open deferrals near its ATH). **DROPPED: earnings PEAD signal now STALE.** Q3 2026 was reported **2026-10-30 = 33 days ago → outside the 30-day fundamentals-signal window** (strategy.md entry criteria). The only within-30d signal is the **cemdisiran/Livsayis FDA approval (2026-11-18, 14 days ago)** — an EPS-exempt catalyst — but it is already fully priced: REGN closed Dec-1 at **$978.28, only −1.38% below its 52-wk high $991.93 (set 2026-11-27, 3 sessions ago)**. Entering a name extended at its fresh ATH on a weak-signal-health (ELEVATED_BAR) tape is exactly the chase the market_open guard has (correctly) rejected 12+ times. No fresh REGN catalyst overnight. DROP (consistent with the 2026-12-01 plan).

**Field sweep (no fresh qualifying beat):** Q3 earnings season is winding down (prior runs: ~84% beat rate but aggregate surprise ~2.7%, a 4-year low → very few clean >20% setups). No new in-universe >20% EPS beat with a positive reaction surfaced overnight (Dec-1 AMC / Dec-2 BMO). Previously-screened names (DELL — BIS + margin-break drop; CEG +30% EPS but negative drift; APP / IDXX / ROST / A / HPE / KEYS / NVDA / TGT / WMT / PANW — all below the >20% bar or contaminated) do not re-qualify.

**Watchlist:** only **MRVL** is `status: active` (dropped above — negative reaction + sub-bar EPS). All other rows are `pending_review` (human-gated, NOT tradeable), including **DKS** (added 2026-12-01). No new watchlist adds today — no clean non-universe catalyst surfaced overnight. Regulatory flags on scored names: NONE plannable (MRVL BIS exposure noted as a drop reason). Watchlist flags: NONE.

**Sanity check vs strategy.md:** 0 planned buys → cash floor (≥10%) fine (100% cash), max concurrent (≤8) fine (0/8), max new/week fine (0 of 2 allowed under the ELEVATED_BAR cap), sector cap fine. Nothing to trim.

**Bottom line:** No buy clears the raised bar + full a–i deep-research protocol today. Defensive all-cash posture held since the VRT −8% stop exit (2026-11-02). `market_open` has no orders to place and MUST NOT open any position absent from this plan.
</content>
</invoke>
