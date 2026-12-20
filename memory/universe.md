---
screened_on: 2026-12-20
expires_on: 2026-12-27
total_passed: 283
total_rejected: 1217
universe_scope: S&P 1500 (S&P 500 + S&P 400 + S&P 600)
source_500: https://en.wikipedia.org/wiki/List_of_S%26P_500_companies
source_400: https://en.wikipedia.org/wiki/List_of_S%26P_400_companies
source_600: https://en.wikipedia.org/wiki/List_of_S%26P_600_companies
---

# Universe

Pre-computed list of tickers that pass `memory/strategy.md` universe filters:

- S&P 1500 constituent (S&P 500 large-cap + S&P 400 mid-cap + S&P 600 small-cap)
- Price ≥ $10/share
- 20-day average dollar volume ≥ $20M (IEX feed)
- US primary listing
- Not a recent IPO (< 180 days since listing)

**Written only by `routines/universe_refresh.md`** (Sundays 18:00 ET). Consumed read-only by `pre_market`, `market_open`, and `midday`. The cache is valid for 7 days — if `expires_on` is in the past, trading routines abort with a Discord notice and wait for the next weekend refresh.

## Columns

- `ticker` — symbol
- `last_price` — most recent daily close used in screening (USD)
- `avg_dollar_volume_20d` — mean of `close × volume` across the last 20 trading days (USD, IEX feed)
- `sector` — GICS sector
- `cap_tier` — index tier: `large` (S&P 500), `mid` (S&P 400), `small` (S&P 600)
- `earnings_date_next` — next scheduled earnings report (`unknown`; `pre_market` re-verifies)
- `screened_on` — date the row was produced

| ticker | last_price | avg_dollar_volume_20d | sector | cap_tier | earnings_date_next | screened_on |
|--------|------------|-----------------------|--------|----------|--------------------|-------------|
| A | $184.81 | $24,351,287 | Health Care | large | unknown | 2026-12-20 |
| AAL | $12.34 | $30,702,647 | Industrials | mid | unknown | 2026-12-20 |
| AAPL | $337.98 | $502,983,896 | Information Technology | large | unknown | 2026-12-20 |
| ABBV | $285.13 | $77,948,930 | Health Care | large | unknown | 2026-12-20 |
| ABNB | $184.37 | $41,086,580 | Consumer Discretionary | large | unknown | 2026-12-20 |
| ABT | $104.91 | $42,484,976 | Health Care | large | unknown | 2026-12-20 |
| ACN | $222.09 | $69,084,686 | Information Technology | large | unknown | 2026-12-20 |
| ADBE | $205.14 | $44,594,523 | Information Technology | large | unknown | 2026-12-20 |
| ADI | $367.16 | $70,793,181 | Information Technology | large | unknown | 2026-12-20 |
| ADP | $311.05 | $26,836,810 | Industrials | large | unknown | 2026-12-20 |
| ADSK | $222.77 | $26,098,081 | Information Technology | large | unknown | 2026-12-20 |
| AJG | $280.51 | $25,398,612 | Financials | large | unknown | 2026-12-20 |
| AKAM | $119.21 | $30,170,691 | Information Technology | large | unknown | 2026-12-20 |
| ALL | $256.39 | $25,271,940 | Financials | large | unknown | 2026-12-20 |
| AMAT | $328.21 | $91,952,990 | Information Technology | large | unknown | 2026-12-20 |
| AMD | $512.88 | $367,559,316 | Information Technology | large | unknown | 2026-12-20 |
| AMGN | $475.34 | $44,561,528 | Health Care | large | unknown | 2026-12-20 |
| AMT | $198.26 | $28,250,001 | Real Estate | large | unknown | 2026-12-20 |
| AMZN | $264.68 | $406,322,987 | Consumer Discretionary | large | unknown | 2026-12-20 |
| ANET | $226.23 | $79,736,539 | Information Technology | large | unknown | 2026-12-20 |
| AON | $320.10 | $22,245,464 | Financials | large | unknown | 2026-12-20 |
| APH | $78.63 | $81,196,264 | Information Technology | large | unknown | 2026-12-20 |
| APO | $114.15 | $24,578,174 | Financials | large | unknown | 2026-12-20 |
| APP | $491.78 | $88,037,081 | Communication Services | large | unknown | 2026-12-20 |
| ATI | $212.24 | $22,978,801 | Industrials | mid | unknown | 2026-12-20 |
| AVGO | $391.28 | $378,187,737 | Information Technology | large | unknown | 2026-12-20 |
| AXON | $441.13 | $33,883,070 | Industrials | large | unknown | 2026-12-20 |
| AXP | $302.11 | $36,319,712 | Financials | large | unknown | 2026-12-20 |
| AZO | $2931.52 | $47,731,339 | Consumer Discretionary | large | unknown | 2026-12-20 |
| BA | $156.35 | $49,788,147 | Industrials | large | unknown | 2026-12-20 |
| BAC | $46.57 | $148,565,760 | Financials | large | unknown | 2026-12-20 |
| BBY | $95.92 | $20,203,932 | Consumer Discretionary | large | unknown | 2026-12-20 |
| BDX | $207.97 | $22,195,212 | Health Care | large | unknown | 2026-12-20 |
| BIIB | $298.61 | $24,577,750 | Health Care | large | unknown | 2026-12-20 |
| BKNG | $153.19 | $46,138,800 | Consumer Discretionary | large | unknown | 2026-12-20 |
| BKR | $47.26 | $20,880,124 | Energy | large | unknown | 2026-12-20 |
| BLK | $1106.90 | $41,762,901 | Financials | large | unknown | 2026-12-20 |
| BMY | $55.00 | $39,686,397 | Health Care | large | unknown | 2026-12-20 |
| BRK.B | $576.71 | $85,459,412 | Financials | large | unknown | 2026-12-20 |
| BSX | $45.03 | $53,593,828 | Health Care | large | unknown | 2026-12-20 |
| BURL | $225.65 | $23,603,821 | Consumer Discretionary | mid | unknown | 2026-12-20 |
| BX | $113.69 | $24,183,615 | Financials | large | unknown | 2026-12-20 |
| C | $110.52 | $61,697,822 | Financials | large | unknown | 2026-12-20 |
| CAH | $268.25 | $27,711,977 | Health Care | large | unknown | 2026-12-20 |
| CARR | $49.21 | $24,564,452 | Industrials | large | unknown | 2026-12-20 |
| CASY | $776.20 | $22,060,304 | Consumer Staples | large | unknown | 2026-12-20 |
| CAT | $571.76 | $80,311,124 | Industrials | large | unknown | 2026-12-20 |
| CB | $354.62 | $33,728,073 | Financials | large | unknown | 2026-12-20 |
| CCL | $31.25 | $37,177,511 | Consumer Discretionary | large | unknown | 2026-12-20 |
| CDE | $12.62 | $24,023,737 | Materials | mid | unknown | 2026-12-20 |
| CDNS | $324.20 | $36,173,305 | Information Technology | large | unknown | 2026-12-20 |
| CEG | $273.71 | $48,246,408 | Utilities | large | unknown | 2026-12-20 |
| CFG | $54.72 | $25,979,233 | Financials | large | unknown | 2026-12-20 |
| CHTR | $184.03 | $25,679,076 | Communication Services | large | unknown | 2026-12-20 |
| CI | $254.92 | $24,943,402 | Health Care | large | unknown | 2026-12-20 |
| CIEN | $293.34 | $42,963,668 | Information Technology | large | unknown | 2026-12-20 |
| CL | $95.21 | $26,112,025 | Consumer Staples | large | unknown | 2026-12-20 |
| CMCSA | $26.62 | $53,769,484 | Communication Services | large | unknown | 2026-12-20 |
| CME | $312.29 | $32,886,498 | Financials | large | unknown | 2026-12-20 |
| CMG | $35.73 | $44,737,883 | Consumer Discretionary | large | unknown | 2026-12-20 |
| CMI | $433.36 | $31,148,431 | Industrials | large | unknown | 2026-12-20 |
| COF | $170.91 | $38,017,293 | Financials | large | unknown | 2026-12-20 |
| COHR | $293.31 | $80,077,190 | Information Technology | large | unknown | 2026-12-20 |
| COIN | $93.67 | $34,559,542 | Financials | large | unknown | 2026-12-20 |
| COP | $129.83 | $38,103,560 | Energy | large | unknown | 2026-12-20 |
| COR | $352.01 | $23,909,207 | Health Care | large | unknown | 2026-12-20 |
| COST | $1040.70 | $101,683,565 | Consumer Staples | large | unknown | 2026-12-20 |
| CPAY | $471.28 | $22,734,807 | Financials | large | unknown | 2026-12-20 |
| CPRT | $32.29 | $27,497,123 | Industrials | large | unknown | 2026-12-20 |
| CRH | $85.85 | $23,228,764 | Materials | large | unknown | 2026-12-20 |
| CRL | $345.58 | $20,370,284 | Health Care | large | unknown | 2026-12-20 |
| CRM | $157.72 | $70,245,670 | Information Technology | large | unknown | 2026-12-20 |
| CRWD | $255.07 | $114,804,504 | Information Technology | large | unknown | 2026-12-20 |
| CSCO | $130.98 | $131,543,611 | Information Technology | large | unknown | 2026-12-20 |
| CSX | $48.12 | $37,869,195 | Industrials | large | unknown | 2026-12-20 |
| CTAS | $224.45 | $37,334,316 | Industrials | large | unknown | 2026-12-20 |
| CVNA | $79.69 | $45,210,904 | Consumer Discretionary | large | unknown | 2026-12-20 |
| CVS | $79.03 | $69,795,707 | Health Care | large | unknown | 2026-12-20 |
| CVX | $200.66 | $46,858,432 | Energy | large | unknown | 2026-12-20 |
| D | $65.39 | $25,526,796 | Utilities | large | unknown | 2026-12-20 |
| DAL | $81.64 | $20,629,640 | Industrials | large | unknown | 2026-12-20 |
| DASH | $171.63 | $43,814,978 | Consumer Discretionary | large | unknown | 2026-12-20 |
| DDOG | $203.17 | $51,889,439 | Information Technology | large | unknown | 2026-12-20 |
| DE | $623.45 | $54,329,870 | Industrials | large | unknown | 2026-12-20 |
| DELL | $354.58 | $112,472,447 | Information Technology | large | unknown | 2026-12-20 |
| DG | $141.25 | $22,605,191 | Consumer Staples | large | unknown | 2026-12-20 |
| DHR | $233.21 | $35,742,512 | Health Care | large | unknown | 2026-12-20 |
| DIS | $129.12 | $81,727,459 | Communication Services | large | unknown | 2026-12-20 |
| DKS | $131.74 | $21,128,964 | Consumer Discretionary | mid | unknown | 2026-12-20 |
| DLR | $172.85 | $20,537,310 | Real Estate | large | unknown | 2026-12-20 |
| DLTR | $151.18 | $21,029,998 | Consumer Staples | large | unknown | 2026-12-20 |
| DUK | $125.49 | $30,316,350 | Utilities | large | unknown | 2026-12-20 |
| DVN | $40.94 | $42,542,409 | Energy | large | unknown | 2026-12-20 |
| DXCM | $79.15 | $23,740,585 | Health Care | large | unknown | 2026-12-20 |
| EBAY | $101.09 | $33,427,115 | Consumer Discretionary | large | unknown | 2026-12-20 |
| EL | $107.65 | $23,929,764 | Consumer Staples | large | unknown | 2026-12-20 |
| ELV | $370.91 | $32,416,428 | Health Care | large | unknown | 2026-12-20 |
| EMR | $162.53 | $35,504,835 | Industrials | large | unknown | 2026-12-20 |
| ENTG | $159.92 | $20,780,191 | Information Technology | mid | unknown | 2026-12-20 |
| EOG | $141.47 | $32,421,580 | Energy | large | unknown | 2026-12-20 |
| EQIX | $1054.43 | $33,063,626 | Real Estate | large | unknown | 2026-12-20 |
| EQT | $46.92 | $33,568,602 | Energy | large | unknown | 2026-12-20 |
| ETN | $335.42 | $52,657,725 | Industrials | large | unknown | 2026-12-20 |
| EXC | $43.43 | $24,789,748 | Utilities | large | unknown | 2026-12-20 |
| F | $11.86 | $29,217,224 | Consumer Discretionary | large | unknown | 2026-12-20 |
| FANG | $169.79 | $39,551,349 | Energy | large | unknown | 2026-12-20 |
| FAST | $52.18 | $21,744,529 | Industrials | large | unknown | 2026-12-20 |
| FCX | $50.89 | $41,673,398 | Materials | large | unknown | 2026-12-20 |
| FFIV | $454.23 | $37,669,310 | Information Technology | large | unknown | 2026-12-20 |
| FICO | $632.60 | $21,214,614 | Information Technology | large | unknown | 2026-12-20 |
| FITB | $46.54 | $30,866,352 | Financials | large | unknown | 2026-12-20 |
| FIVE | $194.90 | $21,045,922 | Consumer Discretionary | mid | unknown | 2026-12-20 |
| FIX | $1217.57 | $29,371,262 | Industrials | large | unknown | 2026-12-20 |
| FLEX | $88.81 | $21,135,225 | Information Technology | large | unknown | 2026-12-20 |
| FN | $387.69 | $22,419,145 | Information Technology | mid | unknown | 2026-12-20 |
| FTNT | $189.82 | $46,633,739 | Information Technology | large | unknown | 2026-12-20 |
| GE | $339.36 | $66,100,790 | Industrials | large | unknown | 2026-12-20 |
| GEV | $818.28 | $127,354,256 | Industrials | large | unknown | 2026-12-20 |
| GILD | $156.52 | $47,265,145 | Health Care | large | unknown | 2026-12-20 |
| GIS | $29.95 | $20,332,943 | Consumer Staples | large | unknown | 2026-12-20 |
| GLW | $111.64 | $37,988,910 | Information Technology | large | unknown | 2026-12-20 |
| GM | $85.09 | $28,646,887 | Consumer Discretionary | large | unknown | 2026-12-20 |
| GOOG | $278.68 | $200,559,919 | Communication Services | large | unknown | 2026-12-20 |
| GOOGL | $282.45 | $328,661,756 | Communication Services | large | unknown | 2026-12-20 |
| GS | $823.73 | $103,539,068 | Financials | large | unknown | 2026-12-20 |
| HAL | $29.42 | $21,744,821 | Energy | large | unknown | 2026-12-20 |
| HBAN | $13.24 | $27,459,182 | Financials | large | unknown | 2026-12-20 |
| HCA | $490.39 | $33,630,533 | Health Care | large | unknown | 2026-12-20 |
| HD | $332.26 | $58,620,705 | Consumer Discretionary | large | unknown | 2026-12-20 |
| HLT | $350.44 | $36,425,934 | Consumer Discretionary | large | unknown | 2026-12-20 |
| HON | $227.41 | $28,906,456 | Industrials | large | unknown | 2026-12-20 |
| HOOD | $73.16 | $48,701,437 | Financials | large | unknown | 2026-12-20 |
| HPE | $48.32 | $42,324,764 | Information Technology | large | unknown | 2026-12-20 |
| HPQ | $29.86 | $29,495,686 | Information Technology | large | unknown | 2026-12-20 |
| HSY | $168.83 | $25,411,057 | Consumer Staples | large | unknown | 2026-12-20 |
| HUM | $431.64 | $34,218,356 | Health Care | large | unknown | 2026-12-20 |
| HWM | $240.69 | $31,413,220 | Industrials | large | unknown | 2026-12-20 |
| IBKR | $81.39 | $20,527,544 | Financials | large | unknown | 2026-12-20 |
| IBM | $277.32 | $68,094,193 | Information Technology | large | unknown | 2026-12-20 |
| ICE | $176.37 | $46,373,968 | Financials | large | unknown | 2026-12-20 |
| INTC | $58.86 | $197,542,148 | Information Technology | large | unknown | 2026-12-20 |
| INTU | $277.75 | $54,623,373 | Information Technology | large | unknown | 2026-12-20 |
| IQV | $268.84 | $22,208,518 | Health Care | large | unknown | 2026-12-20 |
| ISRG | $417.49 | $45,616,447 | Health Care | large | unknown | 2026-12-20 |
| JBL | $313.15 | $23,815,868 | Information Technology | large | unknown | 2026-12-20 |
| JCI | $142.45 | $33,348,687 | Industrials | large | unknown | 2026-12-20 |
| JNJ | $254.08 | $83,332,983 | Health Care | large | unknown | 2026-12-20 |
| JPM | $304.19 | $90,071,756 | Financials | large | unknown | 2026-12-20 |
| KDP | $33.34 | $39,250,909 | Consumer Staples | large | unknown | 2026-12-20 |
| KEY | $17.91 | $21,787,056 | Financials | large | unknown | 2026-12-20 |
| KEYS | $332.74 | $22,987,867 | Information Technology | large | unknown | 2026-12-20 |
| KHC | $23.51 | $24,467,593 | Consumer Staples | large | unknown | 2026-12-20 |
| KKR | $92.22 | $22,720,761 | Financials | large | unknown | 2026-12-20 |
| KLAC | $152.81 | $74,111,231 | Information Technology | large | unknown | 2026-12-20 |
| KMB | $102.79 | $30,129,965 | Consumer Staples | large | unknown | 2026-12-20 |
| KMI | $32.53 | $28,172,919 | Energy | large | unknown | 2026-12-20 |
| KO | $93.39 | $98,121,532 | Consumer Staples | large | unknown | 2026-12-20 |
| KR | $68.76 | $22,434,666 | Consumer Staples | large | unknown | 2026-12-20 |
| LII | $345.87 | $21,638,456 | Industrials | large | unknown | 2026-12-20 |
| LIN | $494.09 | $48,733,956 | Materials | large | unknown | 2026-12-20 |
| LITE | $691.38 | $80,792,397 | Information Technology | large | unknown | 2026-12-20 |
| LLY | $1316.21 | $156,006,080 | Health Care | large | unknown | 2026-12-20 |
| LMT | $601.14 | $26,176,528 | Industrials | large | unknown | 2026-12-20 |
| LOW | $218.13 | $33,465,957 | Consumer Discretionary | large | unknown | 2026-12-20 |
| LRCX | $197.17 | $97,352,605 | Information Technology | large | unknown | 2026-12-20 |
| LSCC | $185.12 | $47,324,412 | Information Technology | mid | unknown | 2026-12-20 |
| LYV | $190.39 | $28,891,171 | Communication Services | large | unknown | 2026-12-20 |
| MA | $655.04 | $104,956,622 | Financials | large | unknown | 2026-12-20 |
| MAR | $402.92 | $31,966,819 | Consumer Discretionary | large | unknown | 2026-12-20 |
| MCD | $282.58 | $44,326,910 | Consumer Discretionary | large | unknown | 2026-12-20 |
| MCHP | $64.53 | $37,723,196 | Information Technology | large | unknown | 2026-12-20 |
| MCK | $1059.32 | $36,848,638 | Health Care | large | unknown | 2026-12-20 |
| MDLZ | $63.11 | $40,937,843 | Consumer Staples | large | unknown | 2026-12-20 |
| MDT | $93.18 | $56,469,891 | Health Care | large | unknown | 2026-12-20 |
| META | $712.45 | $389,895,998 | Communication Services | large | unknown | 2026-12-20 |
| MLM | $545.70 | $36,127,147 | Materials | large | unknown | 2026-12-20 |
| MMM | $185.44 | $29,316,046 | Industrials | large | unknown | 2026-12-20 |
| MNST | $44.31 | $30,676,958 | Consumer Staples | large | unknown | 2026-12-20 |
| MO | $76.39 | $27,622,821 | Consumer Staples | large | unknown | 2026-12-20 |
| MPC | $359.77 | $42,328,194 | Energy | large | unknown | 2026-12-20 |
| MPWR | $1537.01 | $42,632,213 | Information Technology | large | unknown | 2026-12-20 |
| MRK | $136.12 | $64,308,631 | Health Care | large | unknown | 2026-12-20 |
| MRNA | $240.66 | $76,036,771 | Health Care | large | unknown | 2026-12-20 |
| MRSH | $207.49 | $28,642,985 | Financials | large | unknown | 2026-12-20 |
| MRVL | $175.28 | $129,135,392 | Information Technology | large | unknown | 2026-12-20 |
| MS | $168.25 | $71,553,403 | Financials | large | unknown | 2026-12-20 |
| MSCI | $636.25 | $20,190,577 | Financials | large | unknown | 2026-12-20 |
| MSFT | $452.37 | $448,975,110 | Information Technology | large | unknown | 2026-12-20 |
| MSI | $558.51 | $36,346,655 | Information Technology | large | unknown | 2026-12-20 |
| MU | $806.55 | $579,188,632 | Information Technology | large | unknown | 2026-12-20 |
| NEE | $82.25 | $52,766,835 | Utilities | large | unknown | 2026-12-20 |
| NEM | $106.15 | $31,330,293 | Materials | large | unknown | 2026-12-20 |
| NFLX | $61.55 | $152,617,251 | Communication Services | large | unknown | 2026-12-20 |
| NKE | $31.76 | $49,238,851 | Consumer Discretionary | large | unknown | 2026-12-20 |
| NOC | $560.85 | $22,221,080 | Industrials | large | unknown | 2026-12-20 |
| NOW | $79.49 | $65,059,206 | Information Technology | large | unknown | 2026-12-20 |
| NTAP | $198.14 | $20,631,782 | Information Technology | large | unknown | 2026-12-20 |
| NVDA | $141.34 | $1,179,599,847 | Information Technology | large | unknown | 2026-12-20 |
| NVT | $120.67 | $22,530,379 | Industrials | mid | unknown | 2026-12-20 |
| NXPI | $273.54 | $53,258,920 | Information Technology | large | unknown | 2026-12-20 |
| O | $58.15 | $22,409,580 | Real Estate | large | unknown | 2026-12-20 |
| ON | $71.82 | $27,925,748 | Information Technology | large | unknown | 2026-12-20 |
| ORCL | $120.50 | $126,631,641 | Information Technology | large | unknown | 2026-12-20 |
| ORLY | $86.24 | $30,248,872 | Consumer Discretionary | large | unknown | 2026-12-20 |
| OXY | $50.13 | $26,830,037 | Energy | large | unknown | 2026-12-20 |
| PANW | $487.33 | $144,011,986 | Information Technology | large | unknown | 2026-12-20 |
| PCG | $14.72 | $24,722,687 | Utilities | large | unknown | 2026-12-20 |
| PEP | $139.39 | $46,265,321 | Consumer Staples | large | unknown | 2026-12-20 |
| PFE | $25.82 | $60,349,636 | Health Care | large | unknown | 2026-12-20 |
| PG | $174.31 | $69,570,095 | Consumer Staples | large | unknown | 2026-12-20 |
| PGR | $226.19 | $32,692,197 | Financials | large | unknown | 2026-12-20 |
| PH | $939.28 | $30,504,915 | Industrials | large | unknown | 2026-12-20 |
| PINS | $19.78 | $20,465,355 | Communication Services | mid | unknown | 2026-12-20 |
| PLTR | $204.31 | $107,184,106 | Information Technology | large | unknown | 2026-12-20 |
| PM | $180.96 | $68,880,176 | Consumer Staples | large | unknown | 2026-12-20 |
| PSX | $246.41 | $36,741,723 | Energy | large | unknown | 2026-12-20 |
| PWR | $658.11 | $66,161,955 | Industrials | large | unknown | 2026-12-20 |
| PYPL | $55.36 | $21,546,071 | Financials | large | unknown | 2026-12-20 |
| QCOM | $168.84 | $61,738,587 | Information Technology | large | unknown | 2026-12-20 |
| RCL | $325.17 | $31,934,819 | Consumer Discretionary | large | unknown | 2026-12-20 |
| REGN | $1029.95 | $40,132,587 | Health Care | large | unknown | 2026-12-20 |
| RF | $24.14 | $20,399,202 | Financials | large | unknown | 2026-12-20 |
| ROIV | $41.68 | $20,380,511 | Health Care | mid | unknown | 2026-12-20 |
| ROK | $398.34 | $24,311,149 | Industrials | large | unknown | 2026-12-20 |
| ROST | $199.21 | $39,835,526 | Consumer Discretionary | large | unknown | 2026-12-20 |
| RTX | $201.69 | $29,831,878 | Industrials | large | unknown | 2026-12-20 |
| SBUX | $104.87 | $40,612,443 | Consumer Discretionary | large | unknown | 2026-12-20 |
| SCHW | $92.79 | $49,017,193 | Financials | large | unknown | 2026-12-20 |
| SHW | $340.79 | $27,136,257 | Materials | large | unknown | 2026-12-20 |
| SLB | $44.83 | $39,435,010 | Energy | large | unknown | 2026-12-20 |
| SMCI | $26.08 | $39,159,643 | Information Technology | large | unknown | 2026-12-20 |
| SNDK | $92.32 | $216,113,958 | Information Technology | large | unknown | 2026-12-20 |
| SNPS | $480.95 | $51,016,691 | Information Technology | large | unknown | 2026-12-20 |
| SO | $91.79 | $26,320,279 | Utilities | large | unknown | 2026-12-20 |
| SPGI | $461.32 | $37,182,471 | Financials | large | unknown | 2026-12-20 |
| SRE | $78.02 | $21,951,660 | Utilities | large | unknown | 2026-12-20 |
| STX | $613.63 | $98,955,172 | Information Technology | large | unknown | 2026-12-20 |
| SYK | $290.23 | $41,666,181 | Health Care | large | unknown | 2026-12-20 |
| T | $23.60 | $54,168,610 | Communication Services | large | unknown | 2026-12-20 |
| TDG | $1268.33 | $30,117,215 | Industrials | large | unknown | 2026-12-20 |
| TEL | $214.58 | $23,959,627 | Information Technology | large | unknown | 2026-12-20 |
| TER | $245.57 | $30,923,933 | Information Technology | large | unknown | 2026-12-20 |
| TFC | $42.11 | $24,882,315 | Financials | large | unknown | 2026-12-20 |
| TGT | $166.80 | $31,209,028 | Consumer Staples | large | unknown | 2026-12-20 |
| TJX | $140.00 | $62,590,125 | Consumer Discretionary | large | unknown | 2026-12-20 |
| TLN | $409.28 | $23,637,071 | Utilities | mid | unknown | 2026-12-20 |
| TMO | $712.35 | $66,437,039 | Health Care | large | unknown | 2026-12-20 |
| TMUS | $164.96 | $33,525,872 | Communication Services | large | unknown | 2026-12-20 |
| TRGP | $305.72 | $24,864,085 | Energy | large | unknown | 2026-12-20 |
| TRV | $380.32 | $23,027,430 | Financials | large | unknown | 2026-12-20 |
| TSCO | $35.46 | $26,163,028 | Consumer Discretionary | large | unknown | 2026-12-20 |
| TSLA | $393.46 | $344,823,963 | Consumer Discretionary | large | unknown | 2026-12-20 |
| TT | $396.41 | $36,813,572 | Industrials | large | unknown | 2026-12-20 |
| TTWO | $210.10 | $41,064,315 | Communication Services | large | unknown | 2026-12-20 |
| TXN | $299.92 | $81,497,292 | Information Technology | large | unknown | 2026-12-20 |
| UAL | $106.83 | $21,231,676 | Industrials | large | unknown | 2026-12-20 |
| UBER | $59.82 | $66,432,310 | Industrials | large | unknown | 2026-12-20 |
| ULTA | $635.76 | $27,198,552 | Consumer Discretionary | large | unknown | 2026-12-20 |
| UNH | $347.29 | $112,425,238 | Health Care | large | unknown | 2026-12-20 |
| UNP | $281.68 | $50,809,176 | Industrials | large | unknown | 2026-12-20 |
| UPS | $109.93 | $32,434,367 | Industrials | large | unknown | 2026-12-20 |
| URI | $1103.50 | $47,154,116 | Industrials | large | unknown | 2026-12-20 |
| USB | $52.40 | $32,719,531 | Financials | large | unknown | 2026-12-20 |
| V | $428.13 | $129,829,974 | Financials | large | unknown | 2026-12-20 |
| VEEV | $270.39 | $22,125,428 | Health Care | large | unknown | 2026-12-20 |
| VLO | $357.31 | $40,142,811 | Energy | large | unknown | 2026-12-20 |
| VMC | $276.37 | $22,739,814 | Materials | large | unknown | 2026-12-20 |
| VRT | $191.80 | $53,317,622 | Industrials | large | unknown | 2026-12-20 |
| VRTX | $524.79 | $37,257,713 | Health Care | large | unknown | 2026-12-20 |
| VST | $139.84 | $29,394,298 | Utilities | large | unknown | 2026-12-20 |
| VZ | $50.04 | $61,542,574 | Communication Services | large | unknown | 2026-12-20 |
| WAT | $483.28 | $30,058,775 | Health Care | large | unknown | 2026-12-20 |
| WDAY | $164.03 | $22,819,070 | Information Technology | large | unknown | 2026-12-20 |
| WDC | $365.18 | $88,759,234 | Information Technology | large | unknown | 2026-12-20 |
| WELL | $253.46 | $37,666,280 | Real Estate | large | unknown | 2026-12-20 |
| WFC | $78.41 | $48,296,864 | Financials | large | unknown | 2026-12-20 |
| WM | $236.37 | $24,344,323 | Industrials | large | unknown | 2026-12-20 |
| WMB | $72.11 | $31,364,343 | Energy | large | unknown | 2026-12-20 |
| WMT | $121.76 | $119,422,814 | Consumer Staples | large | unknown | 2026-12-20 |
| XEL | $77.99 | $70,780,419 | Utilities | large | unknown | 2026-12-20 |
| XOM | $154.22 | $77,845,822 | Energy | large | unknown | 2026-12-20 |
| XYZ | $73.83 | $22,436,708 | Financials | large | unknown | 2026-12-20 |
| ZTS | $80.37 | $20,049,930 | Health Care | large | unknown | 2026-12-20 |
