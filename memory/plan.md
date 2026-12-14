# Daily Plan

Handoff from `pre_market` → `market_open`. Rewritten fresh each pre-market. `market_close` archives the prior day's plan to `memory/archive/plan_<YYYY-MM-DD>.md`.

## Date

2026-12-14 (pre_market ~07:15 ET)

## Planned buys

| ticker | target_qty | limit_price | stop_price | thesis |
|--------|------------|-------------|------------|--------|
| _(none)_ | — | — | — | — |

## Planned sells

| ticker | reason | notes |
|--------|--------|-------|
| _(none)_ | — | book FLAT (0/8, 100% cash) since VRT −8% hard-stop exit 2026-11-02 — nothing to sell |

## Trailing stop conversions (market_open actions)

| ticker | current_stop_id | current_stop_price | action | target_new_stop | basis |
|--------|-----------------|-------------------|--------|-----------------|--------|
| _(none)_ | — | — | — | — | — |

## Notes

**Session posture — BEAR regime + PEAD ELEVATED_BAR (both active → stricter cap governs).**
- **Regime gate (strategy.md):** SPY BEAR. Live Alpaca bars: SPY last close (2026-12-11) $705.35; 200-day MA ≈ $733.24 (per pead_health.md snapshot computed 2026-12-13) → SPY ≈ −28 below 200MA, unambiguous BEAR. Bear rule → max 2 new positions/week, EPS surprise >20% for ALL sectors.
- **PEAD signal-health overlay (pead_health.md, computed 2026-12-13, FRESH, expires 2026-12-20):** posture = **ELEVATED_BAR**; realized_health_60d_pct = **−2.014%**, health_sample_n = **284**, health_ok=false. Overlay → EPS surprise >20% all sectors + cap 2 new positions. Governs NEW entries only.
- **Effective session rules:** EPS-surprise threshold **>20% for ALL sectors**; **max 2 new positions** (both overlays agree on 2 — use the stricter/lower cap). Overlays may only TIGHTEN, never loosen.
- **Macro deferral (strategy.md):** NOT triggered — S&P 500 futures ~+0.4% (up, not down >0.4%) Sunday evening. Moot anyway (bar already >20%).
- DRY_RUN: false (pre_market never trades regardless).

**Gates:** Clock is_open=false but next_open=2026-12-14 (today) → not a holiday, pre-market run by design, proceed. Reconciliation 0/0 PASS (Alpaca /v2/positions=[] matches portfolio.md FLAT; 0 open orders; equity $94,946.98 = last snapshot). Universe cache FRESH (screened 2026-12-13, expires 2026-12-20, 273 rows). Watchlist: 0 `active` rows (all pending_review) → universe-only session.

**Result: 0 planned buys, 0 planned sells.** No ticker in `universe.md` (273) OR the active watchlist (0 active) cleared the >20%-EPS-all-sectors + positive-reaction + outside-3-day-earnings + clean-regulatory gate. Book remains FLAT (0/8, 100% cash). Per strategy.md, plan fewer (zero) buys rather than lowering the bar.

**Candidates evaluated and dropped (overnight/weekend news sweep, last-30-day window ≈ Nov 14 – Dec 14):**
- **CRM** (IT, in-universe) — Q3 adj EPS $4.14 vs $3.45 = **+20.0%** (exactly 20%, NOT >20%) AND stock **−10.9%** after hours on soft guidance. DROP (sub-bar + negative reaction).
- **COST** (Consumer Staples, in-universe) — EPS $5.66 beat by ~$0.74 (**~15%** surprise, < 20% bar); stock dipped. DROP.
- **ADBE** (IT, in-universe) — headline beat but **−5%+** on weak FY27 outlook. DROP (negative reaction).
- **AVGO** (IT, in-universe) — beat/upbeat outlook but stock **fell**. DROP (negative reaction + no clean >20% EPS surprise).
- **CIEN** (IT, in-universe) — EPS $1.89 vs $2.08 = **−9.1% MISS**; ~−6.5% premarket. DROP.
- **NTAP** (IT, in-universe) — EPS $2.84 vs $2.60 = **+9.2%**, < 20% bar. DROP.
- **ULTA** (Consumer Disc., in-universe) — EPS $5.90 vs $5.63 = **+4.8%**, +0.6% AH, slower next-Q guide. DROP (sub-bar).
- **DG** (Consumer Staples, in-universe) — adj EPS $1.49 vs ~$1.41 = **+5.7%**, revenue narrow miss, raised low-end guide, but stock **−4.4% premarket** (Q4 fuel headwind). DROP (sub-bar + negative reaction).
- **KR** (Consumer Staples, in-universe) — adj EPS $1.23 vs $1.16 = **+6.0%**, raised guide; Consumer Staples requires >20%. DROP (sub-bar).
- Prior-wave in-universe names (late Nov) already screened/dropped in research_log: CEG (+30% EPS but failed step-f drift), APP/IDXX/ROST/KEYS/NVDA (sub-bar), MRVL/DELL/MU/REGN (sub-bar or carry-forward drops).

**Regulatory scan (step h):** N/A — no candidate reached the shortlist, so no shelf-registration / BIS export-control deep-scan was run. (No IT/semiconductor candidate advanced.)

**Watchlist flag (pre_market step 2):** **SAIC** (Science Applications Int'l — defense/IT services, S&P 500 constituent ABSENT from the 273-row cache, likely a screen-source gap like PAYC/NET/OKTA/SNOW) reported in the Dec 1–4 window with an **EPS beat + RAISED FY guidance + ~+16% day-of reaction** (Investing.com Dec 1–4 2026 earnings recap: "SAIC — beat — raised — +15.9% premarket"). Added to `watchlist.md` as `status: pending_review` and flagged to Discord. **Not planned** — human-only to set `active`. Caveat: exact current (Dec-2026) EPS-surprise % and full a–i deep-research NOT yet run (web search returned the stale FY2026/Dec-2025 report $2.58 adj vs ~$2.08–2.15 ≈ +20–24%; needs verification against the current release); defense revenue is US-budget/program-timing sensitive.

**Carry-forward flags (human):** ⚠ portfolio.md bloat (~544KB accumulated audit comments, exceeds single-read limit) — recurring human-trim flag (NOT auto-trimmed; needs sign-off). ⚠ trade_log.md VRT buy+sell rows still carry commit_sha `<pending>` (human backfill). ⚠ Doc discrepancy: pre_market.md/market_open.md "(currently 11%)" vs strategy.md Max position size=20% — strategy.md wins per CLAUDE.md (moot this run, 0 buys). ⚠ Many watchlist rows remain `pending_review` awaiting human `active`/clear decision (MRVL, S, FIVE, DKS, AVAV, SAIC, + others).
