# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-11-30 (Monday) — pre_market ~07:20 ET. Posture: **ELEVATED_BAR + BEAR regime** (>20% EPS all sectors, max 2 new positions). Book FLAT 0/8, 100% cash, equity $94,946.98.

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| REGN | 18 | $1,000.00 | $920.00 | **Score 8/10 — Health Care (in-universe, large).** Qualifies this session via the **FDA-catalyst / analyst-revision path** (strategy.md exempts catalyst/analyst entries from the EPS-surprise bar): **cemdisiran (Livsayis) FDA APPROVED Nov-18** for anti-AChR+ gMG — prior binary PDUFA overhang RESOLVED POSITIVELY, 12 days ago (within 30d). The Q3 earnings beat itself (Oct-30) is now 31 days old — just outside the 30-day earnings-signal window — but the PEAD drift is still actively playing out (fresh ATH Nov-27). Q3 2026 (Oct-30 BMO): non-GAAP EPS **$20.07 vs ~$16.08–16.25 = +23.5–24.8% surprise** (clears the raised >20% bar), rev $5.12B +36% YoY (~+11–12% beat). Streak **3+ consecutive beats** (+1). Earnings-day gap **+13.5%** full-day Oct-30 ($817.17→$927.63; overnight ~+6.3%) → >10% (+1). Volume **5.69× 20d avg** on Oct-30. **52-wk high recency: fresh ATH $991.45 close Nov-27 (~1 session ago → TOP priority).** RS vs SPY: REGN +7.62% (Nov-20→27) vs SPY +5.53% = **+2.09pp (outperforming)**. Sector ETF XLV +0.05% vs SPY −5.28% 20d = **+5.33pp (HC leading, rotation IN)**. Analyst conviction: **~10 post-Q3 PT raises / 0 downgrades** + post-FDA Buy reiterations (Canaccord→Buy $992, Guggenheim $1,100, BofA $1,030, Truist $982). Short interest <2% (neutral). Insider neutral. Mgmt quote: *"an outstanding quarter … one of our strongest years ever."* **Top risk: near-ATH extension / chase on a bear tape** (REGN +21% since Oct-30 earnings) + legacy EYLEA biosimilar / Kodiak competition (~31% rev, already priced) — not thesis-breaking within 42d. **Shelf-reg: CLEAN** (2024 WKSI auto-S-3, no 2026 offering, stable ~103M sh, active buybacks). **BIS: N/A** (Health Care). Asset active/tradable (NASDAQ); next earnings Q4 ~late-Jan 2027 (NOT within 3 days ✓). Sized 18 sh × $1,000 = $18,000 = **18.96% of equity** (< 20% cap). Stop $920.00 = −8% hard stop. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0 positions) — no exit criteria can fire. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | No open positions. |

## Notes

- **Gates (all PASS):** `/v2/clock` is_open=false, **next_open 2026-11-30T09:30 ET → opens TODAY (not a holiday) → proceed** (pre_market runs before the open by design). **RECONCILIATION 0/0 PASS:** Alpaca `/v2/positions`=[] MATCHES portfolio.md FLAT (live table 0 data rows; VRT row inside an HTML comment, closed −8% hard stop 2026-11-02). Account ACTIVE, trading_blocked=false, equity/cash $94,946.98 (100% cash), buying_power $379,787.92.
- **Universe cache FRESH:** `memory/universe.md` screened 2026-11-29, expires 2026-12-06 (future) → 308 tickers, read-only, NO re-screen.
- **PEAD signal-health overlay: ELEVATED_BAR + FRESH** (`pead_health.md` computed 2026-11-29, expires 2026-12-06; `realized_health_60d_pct` **−3.234%**, `health_sample_n` 180, health_ok=FALSE). → Session bar raised to **EPS surprise >20% ALL sectors** + **max new positions capped at 2**. This can only tighten, governs ENTRIES only.
- **Regime gate (strategy.md): BEAR.** SPY Nov-27 close **$728.86 < 200MA $733.33 = −0.61%** (IEX, n=219; recomputed, consistent with pead_health spy_above_200ma=false). Bear rule independently forces **>20% all sectors + max 2 new/week**. ELEVATED_BAR + BEAR coincide → take the **stricter cap = 2**; neither halts. Macro-deferral rule MOOT (>20% already binding).
- **Weekly new-position budget:** 0 used this week (last buy VRT 10-29, stopped out 11-02). REGN would make it **1/2**. ✓
- **DRY_RUN: false** (strategy.md) — live mode. (pre_market never trades regardless.)
- **Sizing note:** strategy.md §Capital & sizing = **20% max at entry** (CLAUDE.md: strategy.md wins over the routine text's stale "11%" figure — known doc discrepancy flagged in lessons). REGN sized to 18.96%, under cap.
- **MRVL (active watchlist) — CONSIDERED, DROPPED.** No positive fundamentals signal within 30d: last earnings was fiscal Q2 FY27 (Aug-27, a −7% reaction, >90d ago); mid-Nov price action was the broad AI-chip selloff (crash $168.81 Nov-11 → $122.29 Nov-20, choppy bounce to $141.12 Nov-27) — a **downtrend with negative/failed drift**, not a clean PEAD setup. Semiconductor (would require >20% EPS + BIS scan) but no qualifying catalyst to evaluate. Logged to research_log.
- **Field sweep — no NEW in-universe qualifier.** Q3 2026 season is winding down (84% of S&P 500 beat but surprise margins shrank to ~2.7%, 4-yr low); the Thanksgiving-week calendar (Nov 23–28) produced no fresh in-universe >20% beat. Prior sessions already screened and dropped CEG (+30% EPS but NEGATIVE drift), APP (+6.6%, securities suit), IDXX (~+8%), ROST/A/HPE/KEYS/DELL/DKS/DY (sub-bar). None re-qualify today.
- **Watchlist flags:** none added this session (no new non-universe catalyst spotted).
- **Regulatory flags:** none (REGN shelf-reg clean, BIS N/A).
- **Carry-forward caveat (operational, for human — see lessons.md):** REGN has now been the sole in-cache qualifier and planned-but-not-entered for ~11 sessions (market_open outages + Gate-6e opening-range rejection near its 52-wk high). pre_market's job is to draft the best qualifier; execution/defer handling is market_open's domain. Thesis remains intact and bar-clearing; chase-at-ATH-on-a-bear-tape is the stated top risk.
