# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-07 (pre_market ~07:15 ET, Mon)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | No candidate cleared the ELEVATED_BAR+bear >20%-EPS-all-sectors gate with a clean positive reaction AND a passing regulatory scan. See Notes. |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | Book FLAT (0/8, 100% cash) since VRT −8% hard-stop exit 2026-11-02; no positions, no exit criteria to fire. |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**0 planned buys, 0 planned sells. Book stays FLAT (0/8, 100% cash), equity $94,946.98.** `market_open` MUST NOT open any position absent from this plan.

**Regime / overlay (both active; both tighten — neither halts):**
- **PEAD posture ELEVATED_BAR + FRESH** (pead_health.md computed 2026-12-06, expires 2026-12-13; `realized_health_60d_pct = -2.605%`, `health_sample_n = 210`, `health_ok = false`) → EPS-surprise bar raised to **>20% ALL sectors** + **max 2 new positions**.
- **Regime BEAR** — pead_health snapshot `spy_close 728.08 < spy_200ma 732.42` (`spy_above_200ma = false`); live recompute confirms SPY Dec-4 close $728.16 < 200d MA $734.63 (−0.88%). Bear rule independently forces >20% all sectors + max 2/week. Stricter-of new-position cap = **2**. Macro-deferral MOOT (>20% already enforced).

**Gates:** Clock `is_open=false` pre-mkt, `next_open 2026-12-07T09:30 ET` → opens today, not a holiday → proceed. **RECONCILIATION 0/0 PASS** — Alpaca `/v2/positions`=[] MATCHES portfolio.md FLAT (the VRT row is inside an HTML comment, closed −8% 2026-11-02); account ACTIVE, `trading_blocked=false`, equity **$94,946.98**, cash 100%, buying_power $379,787.92. **Universe FRESH** (276 rows, screened 2026-12-06, expires 2026-12-13) → no re-screen. PEAD overlay FRESH (not stale).

**Why nothing qualified (candidates researched & dropped):**
- **DELL** (universe, IT) — the ONLY in-universe name with a clean >20% EPS surprise: Q3 FY27 (Nov-24 AMC) non-GAAP EPS $9.45 vs ~$6.59–6.76 = **+40–43%**, record rev $54.9B +103% YoY, FY27 guide raised $192B→$202B rev / $25.50→$29.68 EPS, AI backlog $132.3B, +$25B buyback. **DROPPED — MANDATORY step-h.ii EXPORT-CONTROL flag: new BIS interim final rule "Addressing Remote Access to Advanced Semiconductors" (issued 2026-11-16, Fed Reg 2026-11-19, 91 FR 74970) expands advanced-computing export license requirements (adds Brazil/Indonesia/Malaysia/Singapore/Thailand, new end-use controls on remote compute to China/D:5 data centers, rescinds the AI-Diffusion Rule) — materially affects Dell's AI-server export market within the last 30 days.** Per routine step h and MUST-NOT, a regulatory flag drops the candidate regardless of a–g score. **Also step-g thesis-break risk:** structural DRAM/NAND memory-cost margin compression — Morgan Stanley DOUBLE-DOWNGRADE to Underweight PT $110, FY27 GM cut to ~18.2% (−220bp); net post-print analyst DOWNGRADES (TD Cowen→Hold, UBS→Hold, Barclays→Equal-Weight, RBC/Citi cuts). **Also:** earnings-day reaction NEGATIVE (sell-the-news on the +40% beat); stock −40% from its 52-wk high ($594.45, 2026-09-18, 77d ago); XLK lagging SPY 20d — the subsequent ~+18pp-vs-SPY bounce reads as mean-reversion in a broken downtrend, not clean PEAD drift. Consistent with the Dec-1→Dec-4 pre_market drops.
- **CRM** (universe, IT, Dec-2 AMC) — non-GAAP EPS $4.14 vs $3.45 = **exactly +20%** (does NOT exceed 20%); stock **−10/−11%** on weak Q4 guide → negative reaction. DROP.
- **HPE** (universe, IT, late-Nov) — non-GAAP EPS $1.43 vs ~$1.28–1.29 = **~+11%** (<20%, <15%). DROP on threshold (also same Morgan Stanley memory-cost downgrade).
- **MRVL** (ONLY active watchlist, IT/semi, Dec-1 AMC) — Q3 FY27 EPS $1.11 beat cons by **+0.9%** ≪ >20%; rev +52% YoY strong & Q4 guide raised, but shares −3.5% (sell-the-news) + Lumentum $115B all-stock dilution overhang + semi→BIS. Not plannable.
- **TGT** (universe, Cons. Staples, Nov-18) — clean adj ~$2.15 ≈ +3.4% (headline tariff-refund-inflated). DROP.
- **DE** (universe, Industrials, Nov-26) — Q4 EPS $3.89 **MISS** vs $4.07; stock −3%. DROP.
- **ORCL** (universe, IT, reports ~Dec-8) & **AVGO** (universe, IT, reports Dec-9 AMC) — not yet reported + inside the 3-day pre-earnings window. Ineligible.
- Season context (FactSet): Q3 aggregate EPS surprise **~2.7–3.5% (weakest in 4+ years)**; Dell was the only large single-company surprise — clean >20% setups with a positive reaction AND a passing regulatory scan are essentially absent this window.

**Watchlist:** only MRVL `active` (dropped above). All other rows `pending_review` (human-gated, ~28 backlog). **No new watchlist adds** — this week's >15% movers were in-universe (DELL/CRM/HPE/TGT) or already watchlisted (ANF +19.7%); non-universe retail beats (KSS +19.5%, DLTR +11.2%) are low-quality turnarounds, observed but NOT auto-added (sibling-restraint precedent). **Regulatory flags: DELL — BIS "Remote Access to Advanced Semiconductors" rule (drop reason). Watchlist flags: none.**

**Carry-forward (human):** portfolio.md bloat ~525KB (accumulated audit comments exceed single-read limit — needs human-trimmed sign-off); trade_log VRT buy+sell `commit_sha` still `<pending>` (human backfill); **sizing-doc discrepancy: `pre_market.md`/`market_open.md` annotate the size field "(currently 11%)" but `strategy.md` `Max position size at entry` = 20% — strategy.md wins per CLAUDE.md; moot this session (0 buys), but the stale parenthetical should be reconciled.** Log rotation DEFERRED to market_close (pre_market appends only). **DRY_RUN: false.**
