# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-01 (pre_market ~07:15 ET)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No candidate cleared the >20% EPS bar + full a–i protocol under today's ELEVATED_BAR/bear overlay. See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8 positions, 100% cash) — nothing to exit. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**Regime / overlay (both active → stricter rules in force):**
- **PEAD signal-health: `ELEVATED_BAR`** (pead_health.md computed 2026-11-29, FRESH, expires 2026-12-06). `realized_health_60d_pct = -3.234%`, `health_sample_n = 180`, `health_ok = false`. → EPS-surprise bar raised to **>20% for ALL sectors**; max new positions capped at **2**.
- **SPY 200-day regime: BEAR.** Live check this run: SPY 2026-11-30 close 732.13 < 200d MA 733.58 (matches pead_health spy_above_200ma=false). Bear regime independently imposes >20%-all-sectors and max-2-new-per-week. Stricter cap wins → **max 2 new positions**.
- Overlays govern NEW entries only; never affect exits. Book is flat so moot today.
- DRY_RUN: false. Equity $94,946.98 (100% cash). Position size at entry per strategy.md field = **20%** (note: pre_market.md/market_open.md parenthetical "(currently 11%)" is a stale annotation — strategy.md is authoritative per CLAUDE.md; carried-forward human-doc flag).

**Gates:** /v2/clock is_open=false, next_open=2026-12-01 (today) → not a holiday, proceed. Reconciliation 0/0 PASS (Alpaca /v2/positions=[] matches portfolio.md FLAT). Universe cache fresh (expires 2026-12-06, 308 tickers). PEAD overlay fresh (not stale).

**Candidates researched and DROPPED (plan not blank because candidates existed — reasons logged):**

1. **DELL (Information Technology, universe)** — the only universe name with a clean >20% EPS surprise in the 30-day window. Q3 FY27 (reported 2026-11-24 AMC): non-GAAP EPS **$9.45 vs ~$6.56–6.68 consensus = +~41–44% surprise**; record revenue $54.9B (+103% YoY); raised FY27 revenue guide to $202B / non-GAAP EPS $29.68; AI orders $60.2B, backlog $132.3B. **DROPPED on two independent grounds:**
   - **Step h.ii EXPORT CONTROL RISK (mandatory drop regardless of score):** New **BIS interim final rule "Addressing Remote Access to Advanced Semiconductors"** issued 2026-11-16, published in Federal Register 2026-11-19 (within 30 days). Adds license requirements for exports to data centers supplying compute to China-linked entities (>12M TPP threshold); explicitly states incorporation into a foreign-made server does NOT remove chips from EAR jurisdiction, and puts **server makers/distributors** under new customer-due-diligence and recipient-notice requirements. Directly affects Dell's AI-server growth thesis (China/SE-Asia data-center exposure). Per step h: material BIS news in last 30 days → **drop**.
   - **Step g thesis-break risk (independent drop):** Structural memory/DRAM/NAND cost inflation compressing AI-server margins. Morgan Stanley double-downgraded DELL to **Underweight (PT $110)** on 2026-11-17, cutting FY27 gross-margin forecast to 18.2% (-220bp); Barclays → Equal-Weight (memory costs, soft PC, AI-hardware-demand doubts). This risk can plausibly break the thesis within 42 days.
   - Confirming price action (regulatory/risk flags already force the drop; noted for the record): **earnings-day gap was NEGATIVE -9.27%** (Nov-24 close $293.98 → Nov-25 open $266.74) despite the +44% beat — a "sell-the-news" reaction. Stock is **-44.7% below its 52-week high** ($594.45 on 2026-09-18, ~74 cal days ago). Post-earnings analyst reaction net NEGATIVE: TD Cowen → Hold (PT $550→$325), UBS → Hold (PT $500→$365), RBC/Citi PT cuts — the opposite of PEAD's bullish-conviction requirement. 3-day post-gap bounce (+11.7% vs SPY +1.8%, RS +9.9pp) reads as mean-reversion within a broken downtrend, not clean drift. Sector XLK -9.9% vs SPY -3.1% over 20d (IT being rotated OUT, momentum -1).

2. **REGN (Health Care, universe)** — repeatedly planned through late November (12+ consecutive deferrals near its ATH). Q3 2026 beat was strong (non-GAAP EPS $20.07 vs ~$16.1–16.5 cons ≈ +21–25%), but it was **reported 2026-10-30 = 32 days ago → now OUTSIDE the 30-day fundamentals-signal window** (strategy.md entry criteria). **DROPPED: signal stale.** (Aged off the window as of ~2026-11-30; yesterday's plan carried it at the 31-day edge.)

3. **MRVL (Information Technology, ACTIVE watchlist)** — the only `status: active` watchlist ticker. **Reports TODAY 2026-12-01 after market close** → **inside the 3-day earnings window → DROPPED on event risk (step 4).** No fresh post-earnings signal exists yet (pre-report).

**Non-universe / non-active >20% beats in the window (not tradeable — logged for transparency):**
- **DKS (Consumer Disc.)** — Q3 2026: EPS $1.94 vs $1.42 ≈ **+36.6%**, guidance upgraded, ~+14% premarket. S&P 500 member but ABSENT from universe.md cache (screen-source gap). **→ Added to watchlist.md as `pending_review` + Discord flag** (human-only to set active).
- **DKS, SJM (JM Smucker) +25.5%** — but FY guidance DISAPPOINTED (cautious), undercutting the drift thesis → NOT added to watchlist; logged only.
- **BBWI (Bath & Body Works) +116.7%** — off tiny absolute EPS ($0.26 vs $0.12); non-universe small-cap; no clear guidance raise / strong-reaction evidence → logged only, NOT added.
- **ANF (Consumer Disc.)** — fresh Q3 beat (+23.6%); already on watchlist as `pending_review` since 2026-09-10 (no action; human-only to activate).
- **TGT +28% headline but ~$0.50 tariff-refund-inflated** (clean beat far smaller), stock fell on the print → fails/drops. **TJX inline** (+0%), **WMT +1.6%**, **PANW +8.2%**, **Agilent/A ~+7.5%** (incl. $0.07 tariff benefit) — all below the >20% bar → not shortlisted.

**Sanity check vs strategy.md:** 0 planned buys → cash floor (≥10%) fine (100% cash), max concurrent (≤8) fine (0), max new/week fine (0 of 2 allowed under the stricter ELEVATED_BAR/bear cap), sector cap fine. Nothing to trim.

**Bottom line:** No buy clears the raised bar + full a–i deep-research protocol today. Consistent with the defensive all-cash posture held since the VRT -8% stop exit (2026-11-02). `market_open` has no orders to place; `market_open` MUST NOT open any position absent from this plan.
