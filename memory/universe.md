---
screened_on: 2026-12-13
expires_on: 2026-12-20
total_passed: 273
total_rejected: 1221
universe_scope: S&P 1500 (S&P 500 + S&P 400 + S&P 600)
source_500: https://raw.githubusercontent.com/datasets/s-and-p-500-companies/main/data/constituents.csv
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
| A | $176.16 | $26,248,277 | Health Care | large | unknown | 2026-12-13 |
| AAL | $12.91 | $31,775,014 | Industrials | mid | unknown | 2026-12-13 |
| AAPL | $338.50 | $454,429,469 | Information Technology | large | unknown | 2026-12-13 |
| ABBV | $290.69 | $75,854,281 | Health Care | large | unknown | 2026-12-13 |
| ABNB | $189.57 | $40,258,526 | Consumer Discretionary | large | unknown | 2026-12-13 |
| ABT | $104.10 | $41,972,731 | Health Care | large | unknown | 2026-12-13 |
| ACN | $239.06 | $57,247,307 | Information Technology | large | unknown | 2026-12-13 |
| ADBE | $207.88 | $40,990,869 | Information Technology | large | unknown | 2026-12-13 |
| ADI | $338.55 | $72,186,181 | Information Technology | large | unknown | 2026-12-13 |
| ADP | $311.28 | $24,890,052 | Industrials | large | unknown | 2026-12-13 |
| ADSK | $229.38 | $27,731,179 | Information Technology | large | unknown | 2026-12-13 |
| AJG | $276.36 | $22,854,523 | Financials | large | unknown | 2026-12-13 |
| AKAM | $109.32 | $28,337,644 | Information Technology | large | unknown | 2026-12-13 |
| ALL | $251.12 | $22,818,688 | Financials | large | unknown | 2026-12-13 |
| AMAT | $309.83 | $96,442,670 | Information Technology | large | unknown | 2026-12-13 |
| AMD | $420.17 | $434,141,877 | Information Technology | large | unknown | 2026-12-13 |
| AMGN | $472.15 | $38,254,971 | Health Care | large | unknown | 2026-12-13 |
| AMT | $189.20 | $24,541,302 | Real Estate | large | unknown | 2026-12-13 |
| AMZN | $252.27 | $417,819,496 | Consumer Discretionary | large | unknown | 2026-12-13 |
| ANET | $189.57 | $78,788,834 | Information Technology | large | unknown | 2026-12-13 |
| AON | $321.74 | $22,554,224 | Financials | large | unknown | 2026-12-13 |
| APH | $74.53 | $69,361,757 | Information Technology | large | unknown | 2026-12-13 |
| APO | $110.86 | $20,516,153 | Financials | large | unknown | 2026-12-13 |
| APP | $448.33 | $76,668,154 | Information Technology | large | unknown | 2026-12-13 |
| ATI | $204.68 | $21,300,523 | Industrials | mid | unknown | 2026-12-13 |
| AVGO | $350.51 | $332,793,980 | Information Technology | large | unknown | 2026-12-13 |
| AXON | $394.27 | $32,956,493 | Industrials | large | unknown | 2026-12-13 |
| AXP | $300.58 | $40,903,766 | Financials | large | unknown | 2026-12-13 |
| AZO | $3167.46 | $45,526,333 | Consumer Discretionary | large | unknown | 2026-12-13 |
| BA | $159.87 | $46,259,787 | Industrials | large | unknown | 2026-12-13 |
| BAC | $45.33 | $131,143,389 | Financials | large | unknown | 2026-12-13 |
| BBY | $97.53 | $20,026,502 | Consumer Discretionary | large | unknown | 2026-12-13 |
| BDX | $209.79 | $23,229,603 | Health Care | large | unknown | 2026-12-13 |
| BIIB | $301.91 | $23,677,715 | Health Care | large | unknown | 2026-12-13 |
| BKNG | $155.40 | $39,847,037 | Consumer Discretionary | large | unknown | 2026-12-13 |
| BLK | $1087.26 | $38,303,878 | Financials | large | unknown | 2026-12-13 |
| BMY | $59.91 | $33,267,314 | Health Care | large | unknown | 2026-12-13 |
| BRK.B | $560.69 | $77,701,541 | Financials | large | unknown | 2026-12-13 |
| BSX | $43.96 | $50,598,037 | Health Care | large | unknown | 2026-12-13 |
| BURL | $220.38 | $25,292,748 | Consumer Discretionary | mid | unknown | 2026-12-13 |
| BX | $113.23 | $23,758,909 | Financials | large | unknown | 2026-12-13 |
| C | $107.67 | $56,687,932 | Financials | large | unknown | 2026-12-13 |
| CAH | $267.36 | $27,472,660 | Health Care | large | unknown | 2026-12-13 |
| CARR | $50.16 | $20,437,041 | Industrials | large | unknown | 2026-12-13 |
| CASY | $739.88 | $20,258,389 | Consumer Staples | large | unknown | 2026-12-13 |
| CAT | $530.02 | $87,145,442 | Industrials | large | unknown | 2026-12-13 |
| CB | $356.22 | $35,816,508 | Financials | large | unknown | 2026-12-13 |
| CBOE | $373.94 | $21,269,396 | Financials | large | unknown | 2026-12-13 |
| CCL | $29.47 | $33,130,600 | Consumer Discretionary | large | unknown | 2026-12-13 |
| CDE | $12.68 | $24,958,407 | Materials | mid | unknown | 2026-12-13 |
| CDNS | $300.24 | $34,527,971 | Information Technology | large | unknown | 2026-12-13 |
| CEG | $225.90 | $37,970,077 | Utilities | large | unknown | 2026-12-13 |
| CFG | $54.76 | $22,159,916 | Financials | large | unknown | 2026-12-13 |
| CHTR | $175.77 | $26,540,265 | Communication Services | large | unknown | 2026-12-13 |
| CHYM | $33.83 | $20,106,363 | Financials | mid | unknown | 2026-12-13 |
| CI | $258.90 | $26,513,482 | Health Care | large | unknown | 2026-12-13 |
| CIEN | $243.04 | $40,132,736 | Information Technology | large | unknown | 2026-12-13 |
| CL | $96.59 | $28,575,659 | Consumer Staples | large | unknown | 2026-12-13 |
| CMCSA | $26.38 | $51,092,980 | Communication Services | large | unknown | 2026-12-13 |
| CME | $314.52 | $30,877,431 | Financials | large | unknown | 2026-12-13 |
| CMG | $40.02 | $37,933,104 | Consumer Discretionary | large | unknown | 2026-12-13 |
| CMI | $425.57 | $33,302,937 | Industrials | large | unknown | 2026-12-13 |
| CNP | $39.55 | $20,460,080 | Utilities | large | unknown | 2026-12-13 |
| COF | $169.71 | $40,266,432 | Financials | large | unknown | 2026-12-13 |
| COHR | $255.71 | $82,373,252 | Information Technology | large | unknown | 2026-12-13 |
| COIN | $97.54 | $35,837,231 | Financials | large | unknown | 2026-12-13 |
| COP | $128.34 | $36,469,834 | Energy | large | unknown | 2026-12-13 |
| COR | $361.73 | $22,093,720 | Health Care | large | unknown | 2026-12-13 |
| COST | $1048.58 | $99,352,526 | Consumer Staples | large | unknown | 2026-12-13 |
| CPRT | $32.02 | $25,776,706 | Industrials | large | unknown | 2026-12-13 |
| CRH | $90.36 | $22,164,632 | Materials | large | unknown | 2026-12-13 |
| CRL | $326.59 | $20,184,540 | Health Care | large | unknown | 2026-12-13 |
| CRM | $164.62 | $78,716,466 | Information Technology | large | unknown | 2026-12-13 |
| CRWD | $231.34 | $117,578,853 | Information Technology | large | unknown | 2026-12-13 |
| CSCO | $117.56 | $105,358,944 | Information Technology | large | unknown | 2026-12-13 |
| CSX | $48.33 | $36,791,571 | Industrials | large | unknown | 2026-12-13 |
| CTAS | $223.06 | $34,453,052 | Industrials | large | unknown | 2026-12-13 |
| CVNA | $77.98 | $43,044,985 | Consumer Discretionary | large | unknown | 2026-12-13 |
| CVS | $80.18 | $72,586,997 | Health Care | large | unknown | 2026-12-13 |
| CVX | $198.48 | $47,178,193 | Energy | large | unknown | 2026-12-13 |
| D | $63.72 | $26,699,978 | Utilities | large | unknown | 2026-12-13 |
| DASH | $172.30 | $46,179,380 | Consumer Discretionary | large | unknown | 2026-12-13 |
| DDOG | $165.34 | $47,296,885 | Information Technology | large | unknown | 2026-12-13 |
| DE | $629.28 | $56,973,197 | Industrials | large | unknown | 2026-12-13 |
| DELL | $300.35 | $118,307,010 | Information Technology | large | unknown | 2026-12-13 |
| DG | $138.21 | $22,287,628 | Consumer Staples | large | unknown | 2026-12-13 |
| DHR | $222.11 | $38,267,853 | Health Care | large | unknown | 2026-12-13 |
| DIS | $131.66 | $83,315,304 | Communication Services | large | unknown | 2026-12-13 |
| DKS | $133.75 | $20,756,967 | Consumer Discretionary | mid | unknown | 2026-12-13 |
| DLTR | $147.91 | $20,513,314 | Consumer Staples | large | unknown | 2026-12-13 |
| DUK | $126.86 | $32,820,940 | Utilities | large | unknown | 2026-12-13 |
| DVN | $40.91 | $43,909,314 | Energy | large | unknown | 2026-12-13 |
| DXCM | $77.64 | $22,060,788 | Health Care | large | unknown | 2026-12-13 |
| EBAY | $105.60 | $32,397,389 | Consumer Discretionary | large | unknown | 2026-12-13 |
| ECL | $303.01 | $21,217,391 | Materials | large | unknown | 2026-12-13 |
| EL | $109.21 | $24,558,696 | Consumer Staples | large | unknown | 2026-12-13 |
| ELV | $369.63 | $36,196,476 | Health Care | large | unknown | 2026-12-13 |
| EMR | $154.39 | $32,080,122 | Industrials | large | unknown | 2026-12-13 |
| EOG | $140.05 | $31,976,329 | Energy | large | unknown | 2026-12-13 |
| EQIX | $985.09 | $32,039,020 | Real Estate | large | unknown | 2026-12-13 |
| EQT | $49.22 | $27,540,900 | Energy | large | unknown | 2026-12-13 |
| ETN | $320.25 | $52,930,779 | Industrials | large | unknown | 2026-12-13 |
| EXC | $43.59 | $24,360,263 | Utilities | large | unknown | 2026-12-13 |
| EXPE | $256.13 | $21,110,592 | Consumer Discretionary | large | unknown | 2026-12-13 |
| F | $11.67 | $28,840,902 | Consumer Discretionary | large | unknown | 2026-12-13 |
| FANG | $170.02 | $45,932,377 | Energy | large | unknown | 2026-12-13 |
| FAST | $52.41 | $23,163,592 | Industrials | large | unknown | 2026-12-13 |
| FCX | $51.03 | $45,606,844 | Materials | large | unknown | 2026-12-13 |
| FFIV | $399.16 | $25,253,586 | Information Technology | large | unknown | 2026-12-13 |
| FISV | $48.65 | $24,167,671 | Financials | large | unknown | 2026-12-13 |
| FITB | $46.30 | $31,418,395 | Financials | large | unknown | 2026-12-13 |
| FIX | $1099.49 | $31,782,397 | Industrials | large | unknown | 2026-12-13 |
| FN | $332.93 | $20,531,821 | Information Technology | mid | unknown | 2026-12-13 |
| FTNT | $173.06 | $44,051,856 | Information Technology | large | unknown | 2026-12-13 |
| GE | $346.11 | $63,244,809 | Industrials | large | unknown | 2026-12-13 |
| GEV | $685.12 | $128,601,213 | Industrials | large | unknown | 2026-12-13 |
| GILD | $166.20 | $42,653,005 | Health Care | large | unknown | 2026-12-13 |
| GLW | $101.91 | $37,058,047 | Information Technology | large | unknown | 2026-12-13 |
| GM | $84.13 | $21,052,393 | Consumer Discretionary | large | unknown | 2026-12-13 |
| GOOG | $264.74 | $220,107,810 | Communication Services | large | unknown | 2026-12-13 |
| GOOGL | $268.72 | $374,783,606 | Communication Services | large | unknown | 2026-12-13 |
| GS | $792.40 | $103,663,865 | Financials | large | unknown | 2026-12-13 |
| HAL | $27.82 | $20,282,297 | Energy | large | unknown | 2026-12-13 |
| HBAN | $12.62 | $23,952,683 | Financials | large | unknown | 2026-12-13 |
| HCA | $481.30 | $34,316,795 | Health Care | large | unknown | 2026-12-13 |
| HD | $345.99 | $67,985,766 | Consumer Discretionary | large | unknown | 2026-12-13 |
| HLT | $365.08 | $31,511,371 | Consumer Discretionary | large | unknown | 2026-12-13 |
| HON | $227.77 | $27,260,124 | Industrials | large | unknown | 2026-12-13 |
| HOOD | $67.09 | $51,449,893 | Financials | large | unknown | 2026-12-13 |
| HPE | $42.14 | $43,673,447 | Information Technology | large | unknown | 2026-12-13 |
| HPQ | $28.38 | $30,031,343 | Information Technology | large | unknown | 2026-12-13 |
| HSY | $179.64 | $27,423,664 | Consumer Staples | large | unknown | 2026-12-13 |
| HUM | $414.69 | $42,137,486 | Health Care | large | unknown | 2026-12-13 |
| HWM | $234.18 | $32,350,131 | Industrials | large | unknown | 2026-12-13 |
| IBM | $275.81 | $59,477,515 | Information Technology | large | unknown | 2026-12-13 |
| ICE | $180.06 | $44,272,561 | Financials | large | unknown | 2026-12-13 |
| INTC | $54.63 | $195,308,338 | Information Technology | large | unknown | 2026-12-13 |
| INTU | $277.52 | $55,119,447 | Information Technology | large | unknown | 2026-12-13 |
| IQV | $255.76 | $23,379,524 | Health Care | large | unknown | 2026-12-13 |
| ISRG | $402.79 | $46,220,661 | Health Care | large | unknown | 2026-12-13 |
| JCI | $134.20 | $33,008,402 | Industrials | large | unknown | 2026-12-13 |
| JNJ | $258.51 | $82,003,597 | Health Care | large | unknown | 2026-12-13 |
| JPM | $302.94 | $81,020,657 | Financials | large | unknown | 2026-12-13 |
| KDP | $32.94 | $51,141,203 | Consumer Staples | large | unknown | 2026-12-13 |
| KEYS | $296.04 | $23,651,056 | Information Technology | large | unknown | 2026-12-13 |
| KHC | $24.57 | $25,155,196 | Consumer Staples | large | unknown | 2026-12-13 |
| KKR | $90.09 | $22,017,486 | Financials | large | unknown | 2026-12-13 |
| KLAC | $142.07 | $70,880,227 | Information Technology | large | unknown | 2026-12-13 |
| KMB | $104.65 | $26,600,817 | Consumer Staples | large | unknown | 2026-12-13 |
| KMI | $31.02 | $28,021,111 | Energy | large | unknown | 2026-12-13 |
| KO | $94.16 | $103,662,066 | Consumer Staples | large | unknown | 2026-12-13 |
| KR | $66.91 | $20,750,142 | Consumer Staples | large | unknown | 2026-12-13 |
| LII | $358.76 | $21,237,272 | Industrials | large | unknown | 2026-12-13 |
| LIN | $504.60 | $49,043,805 | Materials | large | unknown | 2026-12-13 |
| LITE | $574.76 | $78,163,835 | Information Technology | large | unknown | 2026-12-13 |
| LLY | $1374.45 | $149,253,084 | Health Care | large | unknown | 2026-12-13 |
| LMT | $610.21 | $25,421,507 | Industrials | large | unknown | 2026-12-13 |
| LOW | $228.58 | $37,043,752 | Consumer Discretionary | large | unknown | 2026-12-13 |
| LRCX | $182.12 | $101,196,892 | Information Technology | large | unknown | 2026-12-13 |
| LSCC | $149.05 | $33,337,444 | Information Technology | mid | unknown | 2026-12-13 |
| LYV | $195.90 | $24,020,342 | Communication Services | large | unknown | 2026-12-13 |
| MA | $661.40 | $105,360,514 | Financials | large | unknown | 2026-12-13 |
| MAR | $417.67 | $27,970,745 | Consumer Discretionary | large | unknown | 2026-12-13 |
| MCD | $283.86 | $47,910,816 | Consumer Discretionary | large | unknown | 2026-12-13 |
| MCHP | $59.46 | $33,426,315 | Information Technology | large | unknown | 2026-12-13 |
| MCK | $1070.86 | $37,902,549 | Health Care | large | unknown | 2026-12-13 |
| MDLZ | $64.58 | $44,343,624 | Consumer Staples | large | unknown | 2026-12-13 |
| MDT | $91.30 | $50,748,112 | Health Care | large | unknown | 2026-12-13 |
| META | $687.21 | $382,393,819 | Communication Services | large | unknown | 2026-12-13 |
| MLM | $560.60 | $30,312,580 | Materials | large | unknown | 2026-12-13 |
| MMM | $186.53 | $29,223,189 | Industrials | large | unknown | 2026-12-13 |
| MNST | $42.72 | $29,929,019 | Consumer Staples | large | unknown | 2026-12-13 |
| MO | $75.40 | $26,969,818 | Consumer Staples | large | unknown | 2026-12-13 |
| MPC | $347.69 | $43,934,815 | Energy | large | unknown | 2026-12-13 |
| MPWR | $1361.98 | $42,292,477 | Information Technology | large | unknown | 2026-12-13 |
| MRK | $139.18 | $68,696,893 | Health Care | large | unknown | 2026-12-13 |
| MRNA | $235.19 | $66,535,949 | Health Care | large | unknown | 2026-12-13 |
| MRSH | $210.76 | $27,553,896 | Financials | large | unknown | 2026-12-13 |
| MS | $162.22 | $71,427,040 | Financials | large | unknown | 2026-12-13 |
| MSCI | $640.43 | $22,948,894 | Financials | large | unknown | 2026-12-13 |
| MSFT | $439.73 | $474,190,599 | Information Technology | large | unknown | 2026-12-13 |
| MSI | $548.99 | $39,183,379 | Information Technology | large | unknown | 2026-12-13 |
| MU | $756.70 | $536,269,704 | Information Technology | large | unknown | 2026-12-13 |
| NEE | $80.05 | $57,121,397 | Utilities | large | unknown | 2026-12-13 |
| NEM | $108.14 | $32,103,031 | Materials | large | unknown | 2026-12-13 |
| NFLX | $61.89 | $152,226,613 | Communication Services | large | unknown | 2026-12-13 |
| NKE | $34.16 | $51,729,117 | Consumer Discretionary | large | unknown | 2026-12-13 |
| NOC | $568.68 | $22,181,049 | Industrials | large | unknown | 2026-12-13 |
| NOW | $75.55 | $64,635,316 | Information Technology | large | unknown | 2026-12-13 |
| NTAP | $164.24 | $20,253,337 | Information Technology | large | unknown | 2026-12-13 |
| NVDA | $127.39 | $1,394,217,732 | Information Technology | large | unknown | 2026-12-13 |
| NVT | $110.42 | $23,544,478 | Industrials | mid | unknown | 2026-12-13 |
| NXPI | $252.07 | $52,949,498 | Information Technology | large | unknown | 2026-12-13 |
| O | $58.80 | $23,393,694 | Real Estate | large | unknown | 2026-12-13 |
| ON | $63.78 | $22,104,491 | Information Technology | large | unknown | 2026-12-13 |
| ORCL | $97.16 | $103,839,000 | Information Technology | large | unknown | 2026-12-13 |
| ORLY | $90.59 | $30,064,224 | Consumer Discretionary | large | unknown | 2026-12-13 |
| OXY | $50.13 | $30,707,328 | Energy | large | unknown | 2026-12-13 |
| PANW | $439.55 | $160,854,895 | Information Technology | large | unknown | 2026-12-13 |
| PCG | $13.58 | $22,512,377 | Utilities | large | unknown | 2026-12-13 |
| PEP | $133.96 | $41,202,677 | Consumer Staples | large | unknown | 2026-12-13 |
| PFE | $27.81 | $51,204,895 | Health Care | large | unknown | 2026-12-13 |
| PG | $173.06 | $69,750,491 | Consumer Staples | large | unknown | 2026-12-13 |
| PGR | $223.25 | $31,407,855 | Financials | large | unknown | 2026-12-13 |
| PH | $935.67 | $28,745,177 | Industrials | large | unknown | 2026-12-13 |
| PLTR | $179.74 | $106,737,059 | Information Technology | large | unknown | 2026-12-13 |
| PM | $179.37 | $67,670,481 | Consumer Staples | large | unknown | 2026-12-13 |
| PSX | $236.36 | $41,231,899 | Energy | large | unknown | 2026-12-13 |
| PWR | $596.27 | $61,857,108 | Industrials | large | unknown | 2026-12-13 |
| PYPL | $55.47 | $22,195,361 | Financials | large | unknown | 2026-12-13 |
| QCOM | $155.71 | $66,044,862 | Information Technology | large | unknown | 2026-12-13 |
| RCL | $330.46 | $26,570,775 | Consumer Discretionary | large | unknown | 2026-12-13 |
| REGN | $1040.72 | $38,144,066 | Health Care | large | unknown | 2026-12-13 |
| ROK | $386.13 | $24,665,959 | Industrials | large | unknown | 2026-12-13 |
| ROST | $190.23 | $37,025,035 | Consumer Discretionary | large | unknown | 2026-12-13 |
| RTX | $206.17 | $27,933,647 | Industrials | large | unknown | 2026-12-13 |
| SBUX | $102.75 | $38,990,409 | Consumer Discretionary | large | unknown | 2026-12-13 |
| SCHW | $90.36 | $57,055,676 | Financials | large | unknown | 2026-12-13 |
| SHW | $352.04 | $27,799,913 | Materials | large | unknown | 2026-12-13 |
| SLB | $44.10 | $37,178,480 | Energy | large | unknown | 2026-12-13 |
| SMCI | $21.59 | $41,307,289 | Information Technology | large | unknown | 2026-12-13 |
| SNDK | $85.59 | $212,752,827 | Information Technology | large | unknown | 2026-12-13 |
| SNPS | $434.94 | $47,815,429 | Information Technology | large | unknown | 2026-12-13 |
| SO | $92.45 | $33,103,040 | Utilities | large | unknown | 2026-12-13 |
| SPGI | $459.94 | $28,084,250 | Financials | large | unknown | 2026-12-13 |
| STX | $509.10 | $91,672,632 | Information Technology | large | unknown | 2026-12-13 |
| SYK | $300.67 | $41,577,335 | Health Care | large | unknown | 2026-12-13 |
| T | $22.51 | $53,682,576 | Communication Services | large | unknown | 2026-12-13 |
| TDG | $1285.82 | $37,751,219 | Industrials | large | unknown | 2026-12-13 |
| TEL | $206.20 | $22,489,619 | Information Technology | large | unknown | 2026-12-13 |
| TER | $225.46 | $29,682,507 | Information Technology | large | unknown | 2026-12-13 |
| TFC | $42.14 | $23,644,136 | Financials | large | unknown | 2026-12-13 |
| TGT | $164.28 | $35,801,711 | Consumer Staples | large | unknown | 2026-12-13 |
| TJX | $135.06 | $65,901,056 | Consumer Discretionary | large | unknown | 2026-12-13 |
| TLN | $360.92 | $22,917,815 | Utilities | mid | unknown | 2026-12-13 |
| TMO | $671.86 | $65,683,058 | Health Care | large | unknown | 2026-12-13 |
| TMUS | $158.24 | $33,562,177 | Communication Services | large | unknown | 2026-12-13 |
| TRGP | $290.92 | $25,066,870 | Energy | large | unknown | 2026-12-13 |
| TRV | $379.58 | $22,802,583 | Financials | large | unknown | 2026-12-13 |
| TSCO | $35.41 | $30,700,993 | Consumer Discretionary | large | unknown | 2026-12-13 |
| TSLA | $349.10 | $335,234,703 | Consumer Discretionary | large | unknown | 2026-12-13 |
| TT | $400.37 | $39,892,721 | Industrials | large | unknown | 2026-12-13 |
| TTWO | $231.91 | $45,092,507 | Communication Services | large | unknown | 2026-12-13 |
| TXN | $275.66 | $77,115,467 | Information Technology | large | unknown | 2026-12-13 |
| UAL | $113.18 | $25,028,815 | Industrials | large | unknown | 2026-12-13 |
| UBER | $60.38 | $56,577,221 | Industrials | large | unknown | 2026-12-13 |
| ULTA | $637.53 | $22,935,105 | Consumer Discretionary | large | unknown | 2026-12-13 |
| UNH | $341.67 | $146,455,211 | Health Care | large | unknown | 2026-12-13 |
| UNP | $286.65 | $46,097,559 | Industrials | large | unknown | 2026-12-13 |
| UPS | $109.60 | $41,383,475 | Industrials | large | unknown | 2026-12-13 |
| URI | $1056.39 | $45,642,753 | Industrials | large | unknown | 2026-12-13 |
| USB | $52.47 | $30,915,389 | Financials | large | unknown | 2026-12-13 |
| V | $429.31 | $125,616,129 | Financials | large | unknown | 2026-12-13 |
| VEEV | $264.71 | $23,013,621 | Health Care | large | unknown | 2026-12-13 |
| VLO | $332.39 | $42,280,471 | Energy | large | unknown | 2026-12-13 |
| VRT | $172.26 | $56,985,995 | Industrials | large | unknown | 2026-12-13 |
| VRTX | $521.83 | $36,177,038 | Health Care | large | unknown | 2026-12-13 |
| VST | $125.49 | $27,327,054 | Utilities | large | unknown | 2026-12-13 |
| VZ | $47.92 | $56,953,606 | Communication Services | large | unknown | 2026-12-13 |
| WAT | $461.01 | $29,690,744 | Health Care | large | unknown | 2026-12-13 |
| WDAY | $164.06 | $22,151,886 | Information Technology | large | unknown | 2026-12-13 |
| WDC | $304.00 | $76,650,110 | Information Technology | large | unknown | 2026-12-13 |
| WELL | $251.41 | $35,256,631 | Real Estate | large | unknown | 2026-12-13 |
| WFC | $75.59 | $42,734,683 | Financials | large | unknown | 2026-12-13 |
| WM | $240.51 | $24,228,712 | Industrials | large | unknown | 2026-12-13 |
| WMB | $68.63 | $31,513,075 | Energy | large | unknown | 2026-12-13 |
| WMT | $124.15 | $116,625,087 | Consumer Staples | large | unknown | 2026-12-13 |
| WSM | $182.37 | $24,978,085 | Consumer Discretionary | large | unknown | 2026-12-13 |
| WST | $366.33 | $20,854,341 | Health Care | large | unknown | 2026-12-13 |
| WWD | $366.77 | $22,427,954 | Industrials | mid | unknown | 2026-12-13 |
| XEL | $75.51 | $74,488,657 | Utilities | large | unknown | 2026-12-13 |
| XOM | $152.53 | $77,790,876 | Energy | large | unknown | 2026-12-13 |
| XYZ | $74.64 | $22,274,526 | Financials | large | unknown | 2026-12-13 |
