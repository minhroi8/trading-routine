# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-03 (pre_market ~07:17 ET, Thu)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No candidate cleared the entry gate (ELEVATED_BAR: EPS surprise >20% all sectors, with positive reaction/drift). See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8 positions, 100% cash) since VRT −8% hard-stop exit 2026-11-02 — nothing to sell. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — | No open positions and no open stop orders (/v2/orders?status=open=[]). |

## Notes

**Gates (all passed):**
- **Gate 1 (clock):** `/v2/clock` is_open=false (pre-market, ts 2026-12-03T07:16:50 ET), `next_open=2026-12-03T09:30 ET` → opens TODAY, not a holiday → proceed.
- **Gate 2 (reconciliation) 0/0 PASS:** Alpaca `/v2/positions=[]` MATCHES portfolio.md FLAT (live table has 0 data rows; the VRT row is inside an HTML comment, closed −8% 2026-11-02). `/v2/orders?status=open=[]` (no orphan stops). Account ACTIVE, trading_blocked=false, account_blocked=false; equity $94,946.98 = cash $94,946.98 (100%), buying_power $379,787.92, long_market_value $0, balance_asof 2026-12-02.
- **Gate 3 (universe cache freshness) PASS:** `expires_on=2026-12-06` ≥ today 2026-12-03 → FRESH (308 tickers, screened 2026-11-29). No re-screen (universe_refresh owns screening).

**Overlay / regime (NEW-entry bar for this session):**
- **PEAD signal-health: ELEVATED_BAR + FRESH** (`memory/pead_health.md` computed 2026-11-29, expires 2026-12-06; `realized_health_60d_pct = −3.234%`, `health_sample_n = 180`, health_ok=false → trailing realized PEAD drift edge is NOT paying). → **Raise EPS-surprise threshold to >20% for ALL sectors and cap max new positions at 2** for this session. Governs NEW entries only — never exits; can only tighten, never loosen.
- **SPY 200-day regime: BULL (live recompute)** — SPY 2026-12-02 close $738.845 > 200-day MA $734.15 = **+0.64%** (IEX daily bars, n=200). The bear-regime leg of strategy.md is therefore INACTIVE this session. This is the **"bull-and-weak" case** (§1c): ELEVATED_BAR still binds the >20%-all-sectors bar + max-2 cap even though SPY is back above its 200MA. (Note: pead_health.md's `spy_above_200ma:false` reflects the stale Nov-29 snapshot $728.32 < $730.98; SPY has since recovered on the late-Nov relief rally — regime flipped back to bull around Dec-1.)
- **Macro-deferral rule:** MOOT (>20% already enforced by ELEVATED_BAR).
- **Weekly new-position count:** 0/2 (last actual buy VRT 2026-10-29, stopped −8% 2026-11-02; no fills since).
- **DRY_RUN:** false.

**Candidates researched & DROPPED (none reached a–i scoring — none cleared the >20% EPS + positive-reaction gate):**
- **CRM (Salesforce, IT, in-universe)** — Q3 FY27 reported 2026-12-02 AMC: adj EPS $4.14 vs ~$3.45 cons ≈ **+20.0%** (at best right AT the bar, not strictly >20%; beat partly inflated by strategic-investment gains, as in Q2) and revenue $11.6B +13% YoY (beat). **DROP — NEGATIVE reaction / sell-the-news:** stock fell **~−10% to −11%** after hours/pre-market on a weak Q4 guide (Q4 adj EPS guide $3.39–3.41 vs $3.54 est; Q4 rev $12.14–12.29B vs $12.34B est). Analysts cut targets (e.g., Needham Buy but PT $400→$250). Fails step-f drift; cannot score ≥6. (FY adj-EPS guide was raised to $17.31–17.33 vs $16.76 est, but the forward Q4 softness drove the sell-off.)
- **CPRT (Copart, Industrials/Services, in-universe)** — fiscal Q1 2027 (qtr ended 2026-10-31): reported EPS ~$0.35 vs ~$0.38 cons = **EPS MISS**. DROP (no positive >20% surprise; Industrials also requires >20% AND streak ≥2).
- **REGN (Regeneron, Health Care, in-universe)** — **DROP: earnings PEAD signal STALE.** Q3 2026 reported 2026-10-30 = **34 days ago** → outside the 30-day positive-signal window (aged off ~Nov-30; prior 12+ consecutive market_open chase-guard deferrals near its 52-wk high). The only within-30d signal is the cemdisiran/Livsayis FDA approval (2026-11-18, 15d) — fully priced; REGN extended at/near its ATH (~$978–992 area) on a weak-signal-health tape → entering = chase the guard has rejected repeatedly. No fresh overnight catalyst. (Consistent with the 2026-12-01 and 2026-12-02 drops.)
- **MRVL (Marvell, IT/semi — the ONLY active watchlist name)** — reported Q3 FY27 2026-12-01 AMC: non-GAAP EPS $1.11 vs ~$1.10 cons = **+0.9% surprise** ≪ >20% bar; record rev $3.155B +52% YoY (≈in-line); Q4 guide raised but shares slid (**~−3.5%** Dec-2) on Google-AI-deal revenue-timing + custom-ASIC DC-outlook concerns (sell-the-news). EPS-exempt guide-raise path fails on the NEGATIVE reaction. Plus Lumentum $115B all-stock dilution overhang + semi→BIS (Nov-16 Remote-Access rule). Cannot score ≥6. DROP.
- **KR (Kroger, Consumer Staples, in-universe)** — reports **TODAY 2026-12-03 BMO** → inside the 3-day earnings-event window and no post-earnings signal exists pre-report. DROP (event risk, step 4).

**Non-universe / non-active movers observed, NOT added to watchlist (log only):**
- **MDB (MongoDB, non-universe, NOT watchlisted)** — fresh Q3 FY27 (2026-12-01 AMC): rev $781.7M +24% YoY (beat ~$762.5M), raised FY27 guide to $3.055–3.060B. **But reaction NEGATIVE −10% to −17%** (growth decelerated 30%→24%, Firebolt acquisition + interim-CEO/CEO-search overhang) → NOT a clean/compelling PEAD catalyst → NO watchlist add (would only be pending_review anyway; human-gated). (Earlier "+23% surge" search hits were the STALE Dec-2025 FY2026 report — disregarded.)

**Field sweep:** Q3 2026 season winding down (~84% reported, aggregate surprise ~2.7% — a multi-year low). The Dec-1/Dec-2 AMC batch (MRVL, CRM, MDB, OKTA/SNOW [watchlist pending_review — human-gated], NTAP, CPRT) produced no clean in-universe >20% EPS beat with a positive reaction. Prior drops (DELL BIS+margin, CEG +30% but negative drift, APP/IDXX/ROST/A/HPE/KEYS/NVDA/TGT/WMT/PANW sub-bar) do not re-qualify.

**Watchlist:** only MRVL is `status: active` (dropped above). All other rows are `pending_review` (human-only to set active) → not plannable this routine. NO new watchlist adds (no clean non-universe catalyst overnight). Regulatory flags: NONE on any scored/planned name (none reached scoring). Watchlist flags: NONE.

**Sanity-check:** 0 planned buys → all strategy.md caps satisfied trivially (cash 100% ≥ 10% floor; concurrent 0/8 ≤ 8; new-this-week 0/2 ≤ 2 under ELEVATED_BAR; no sector exposure). `market_open` MUST NOT open any position absent from this plan. Defensive all-cash posture held since the VRT −8% stop exit 2026-11-02.

**Carry-forward flags (human):** portfolio.md bloat (~524KB accumulated audit-comment history, exceeds single-read limit) — recurring human-trim flag (NOT auto-trimmed; deleting audit history needs human sign-off). trade_log.md VRT buy+sell rows still carry commit_sha `<pending>` (human backfill). Doc discrepancy: pre_market.md/market_open.md "(currently 11%)" vs strategy.md Max position size=20% — strategy.md wins per CLAUDE.md (moot today, 0 buys). Recurring market_close early-fire schedule flag. Log rotation DEFERRED to market_close (pre_market appends only).
