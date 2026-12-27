---
screened_on: 2026-12-27
expires_on: 2027-01-03
total_passed: 262
total_rejected: 1267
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
| AAL | $12.31 | 27,271,080 | Industrials | mid | unknown | 2026-12-27 |
| AAPL | $345.83 | 427,916,430 | Information Technology | large | unknown | 2026-12-27 |
| ABBV | $292.70 | 61,032,186 | Health Care | large | unknown | 2026-12-27 |
| ABNB | $184.54 | 38,244,749 | Consumer Discretionary | large | unknown | 2026-12-27 |
| ABT | $108.08 | 40,224,738 | Health Care | large | unknown | 2026-12-27 |
| ACN | $225.38 | 66,619,132 | Information Technology | large | unknown | 2026-12-27 |
| ADBE | $209.43 | 43,240,472 | Information Technology | large | unknown | 2026-12-27 |
| ADI | $359.32 | 51,274,740 | Information Technology | large | unknown | 2026-12-27 |
| ADP | $317.56 | 26,533,781 | Industrials | large | unknown | 2026-12-27 |
| ADSK | $218.76 | 21,677,150 | Information Technology | large | unknown | 2026-12-27 |
| AKAM | $118.53 | 29,913,173 | Information Technology | large | unknown | 2026-12-27 |
| ALL | $264.28 | 23,396,711 | Unknown | large | unknown | 2026-12-27 |
| AMAT | $297.61 | 76,084,885 | Information Technology | large | unknown | 2026-12-27 |
| AMD | $481.58 | 282,006,245 | Information Technology | large | unknown | 2026-12-27 |
| AMGN | $476.40 | 38,473,289 | Health Care | large | unknown | 2026-12-27 |
| AMT | $204.01 | 30,209,404 | Real Estate | large | unknown | 2026-12-27 |
| AMZN | $274.28 | 323,910,884 | Consumer Discretionary | large | unknown | 2026-12-27 |
| ANET | $234.60 | 80,379,015 | Information Technology | large | unknown | 2026-12-27 |
| AON | $328.94 | 20,637,125 | Financials | large | unknown | 2026-12-27 |
| APH | $78.44 | 68,760,082 | Information Technology | large | unknown | 2026-12-27 |
| APO | $116.67 | 22,230,930 | Financials | large | unknown | 2026-12-27 |
| APP | $505.97 | 86,092,839 | Unknown | large | unknown | 2026-12-27 |
| ATI | $224.46 | 21,824,350 | Materials | mid | unknown | 2026-12-27 |
| AVGO | $398.42 | 333,322,427 | Information Technology | large | unknown | 2026-12-27 |
| AXON | $440.14 | 31,332,037 | Industrials | large | unknown | 2026-12-27 |
| AXP | $306.50 | 32,423,080 | Unknown | large | unknown | 2026-12-27 |
| AZO | $3054.55 | 43,993,118 | Consumer Discretionary | large | unknown | 2026-12-27 |
| BA | $162.10 | 48,014,080 | Industrials | large | unknown | 2026-12-27 |
| BAC | $47.47 | 132,202,927 | Financials | large | unknown | 2026-12-27 |
| BE | $212.48 | 76,242,599 | Unknown | large | unknown | 2026-12-27 |
| BIIB | $304.38 | 22,913,699 | Unknown | large | unknown | 2026-12-27 |
| BKNG | $153.00 | 44,977,086 | Consumer Discretionary | large | unknown | 2026-12-27 |
| BLK | $1142.15 | 40,387,697 | Unknown | large | unknown | 2026-12-27 |
| BMY | $56.55 | 38,059,450 | Health Care | large | unknown | 2026-12-27 |
| BRK.B | $588.20 | 79,445,016 | Financials | large | unknown | 2026-12-27 |
| BSX | $47.07 | 47,826,147 | Health Care | large | unknown | 2026-12-27 |
| BX | $115.59 | 21,344,521 | Financials | large | unknown | 2026-12-27 |
| C | $112.27 | 56,937,040 | Financials | large | unknown | 2026-12-27 |
| CAH | $278.79 | 25,612,670 | Unknown | large | unknown | 2026-12-27 |
| CARR | $50.99 | 23,791,027 | Unknown | large | unknown | 2026-12-27 |
| CAT | $588.24 | 68,219,144 | Industrials | large | unknown | 2026-12-27 |
| CB | $362.73 | 29,181,867 | Financials | large | unknown | 2026-12-27 |
| CCL | $30.51 | 36,392,118 | Unknown | large | unknown | 2026-12-27 |
| CDE | $12.44 | 21,958,616 | Unknown | mid | unknown | 2026-12-27 |
| CDNS | $279.51 | 36,685,288 | Unknown | large | unknown | 2026-12-27 |
| CEG | $280.66 | 44,839,546 | Unknown | large | unknown | 2026-12-27 |
| CFG | $55.94 | 24,839,287 | Financials | large | unknown | 2026-12-27 |
| CHTR | $184.56 | 24,066,933 | Unknown | large | unknown | 2026-12-27 |
| CHWY | $26.86 | 20,023,249 | Unknown | mid | unknown | 2026-12-27 |
| CI | $264.71 | 22,670,322 | Health Care | large | unknown | 2026-12-27 |
| CIEN | $267.58 | 38,003,747 | Unknown | large | unknown | 2026-12-27 |
| CL | $96.34 | 23,539,088 | Consumer Staples | large | unknown | 2026-12-27 |
| CMCSA | $27.36 | 49,894,584 | Unknown | large | unknown | 2026-12-27 |
| CME | $322.16 | 28,907,330 | Financials | large | unknown | 2026-12-27 |
| CMG | $37.22 | 40,470,393 | Consumer Discretionary | large | unknown | 2026-12-27 |
| CMI | $456.42 | 26,083,280 | Industrials | large | unknown | 2026-12-27 |
| COF | $171.83 | 36,491,854 | Financials | large | unknown | 2026-12-27 |
| COHR | $257.38 | 74,219,210 | Unknown | large | unknown | 2026-12-27 |
| COIN | $101.67 | 31,873,619 | Unknown | large | unknown | 2026-12-27 |
| COP | $136.25 | 38,810,540 | Energy | large | unknown | 2026-12-27 |
| COR | $363.30 | 22,019,416 | Unknown | large | unknown | 2026-12-27 |
| COST | $1052.13 | 90,035,936 | Consumer Staples | large | unknown | 2026-12-27 |
| CPAY | $470.71 | 21,349,325 | Unknown | large | unknown | 2026-12-27 |
| CPRT | $34.16 | 27,138,194 | Industrials | large | unknown | 2026-12-27 |
| CRH | $88.44 | 20,107,403 | Unknown | large | unknown | 2026-12-27 |
| CRM | $156.60 | 67,185,168 | Information Technology | large | unknown | 2026-12-27 |
| CRWD | $259.54 | 85,875,358 | Information Technology | large | unknown | 2026-12-27 |
| CSCO | $133.19 | 132,258,300 | Information Technology | large | unknown | 2026-12-27 |
| CSX | $49.53 | 33,520,637 | Industrials | large | unknown | 2026-12-27 |
| CTAS | $228.26 | 29,894,530 | Industrials | large | unknown | 2026-12-27 |
| CVNA | $80.67 | 38,656,582 | Unknown | large | unknown | 2026-12-27 |
| CVS | $80.42 | 60,850,056 | Health Care | large | unknown | 2026-12-27 |
| CVX | $209.78 | 43,029,243 | Energy | large | unknown | 2026-12-27 |
| D | $67.00 | 23,205,579 | Utilities | large | unknown | 2026-12-27 |
| DAL | $84.33 | 21,273,618 | Industrials | large | unknown | 2026-12-27 |
| DASH | $177.26 | 35,582,061 | Unknown | large | unknown | 2026-12-27 |
| DDOG | $196.83 | 49,170,152 | Unknown | large | unknown | 2026-12-27 |
| DE | $641.26 | 41,751,318 | Industrials | large | unknown | 2026-12-27 |
| DELL | $369.38 | 83,711,288 | Information Technology | large | unknown | 2026-12-27 |
| DG | $139.51 | 20,586,694 | Consumer Staples | large | unknown | 2026-12-27 |
| DHR | $239.45 | 32,546,169 | Health Care | large | unknown | 2026-12-27 |
| DIS | $136.22 | 76,176,372 | Communication Services | large | unknown | 2026-12-27 |
| DUK | $129.20 | 27,782,282 | Utilities | large | unknown | 2026-12-27 |
| DVN | $43.60 | 37,143,309 | Energy | large | unknown | 2026-12-27 |
| DXCM | $81.64 | 23,339,647 | Health Care | large | unknown | 2026-12-27 |
| EBAY | $98.52 | 31,421,442 | Consumer Discretionary | large | unknown | 2026-12-27 |
| EL | $104.08 | 22,336,875 | Consumer Staples | large | unknown | 2026-12-27 |
| ELV | $387.53 | 29,474,893 | Unknown | large | unknown | 2026-12-27 |
| EMR | $164.35 | 32,553,820 | Industrials | large | unknown | 2026-12-27 |
| EOG | $147.79 | 28,094,511 | Energy | large | unknown | 2026-12-27 |
| EQIX | $1072.73 | 28,770,801 | Real Estate | large | unknown | 2026-12-27 |
| EQT | $48.76 | 31,630,580 | Unknown | large | unknown | 2026-12-27 |
| ETN | $335.00 | 43,387,091 | Industrials | large | unknown | 2026-12-27 |
| EXC | $44.04 | 20,976,169 | Utilities | large | unknown | 2026-12-27 |
| F | $12.76 | 28,450,554 | Consumer Discretionary | large | unknown | 2026-12-27 |
| FANG | $174.98 | 32,430,778 | Unknown | large | unknown | 2026-12-27 |
| FCX | $51.20 | 33,060,806 | Materials | large | unknown | 2026-12-27 |
| FFIV | $450.03 | 40,168,791 | Information Technology | large | unknown | 2026-12-27 |
| FITB | $47.31 | 26,503,418 | Financials | large | unknown | 2026-12-27 |
| FIVE | $171.25 | 21,908,130 | Unknown | mid | unknown | 2026-12-27 |
| FIX | $1192.23 | 23,062,548 | Unknown | large | unknown | 2026-12-27 |
| FLEX | $85.37 | 28,798,968 | Unknown | large | unknown | 2026-12-27 |
| FN | $348.73 | 20,119,819 | Unknown | mid | unknown | 2026-12-27 |
| FTNT | $202.13 | 45,873,769 | Information Technology | large | unknown | 2026-12-27 |
| GE | $360.17 | 61,284,783 | Industrials | large | unknown | 2026-12-27 |
| GEV | $814.54 | 105,057,559 | Industrials | large | unknown | 2026-12-27 |
| GILD | $163.39 | 45,631,368 | Health Care | large | unknown | 2026-12-27 |
| GLW | $107.18 | 30,065,195 | Information Technology | large | unknown | 2026-12-27 |
| GM | $91.67 | 31,902,146 | Consumer Discretionary | large | unknown | 2026-12-27 |
| GOOG | $289.14 | 162,075,561 | Communication Services | large | unknown | 2026-12-27 |
| GOOGL | $293.04 | 289,855,872 | Communication Services | large | unknown | 2026-12-27 |
| GS | $819.02 | 73,122,448 | Financials | large | unknown | 2026-12-27 |
| HBAN | $13.58 | 26,722,966 | Financials | large | unknown | 2026-12-27 |
| HCA | $515.55 | 29,823,156 | Health Care | large | unknown | 2026-12-27 |
| HD | $332.29 | 48,796,399 | Consumer Discretionary | large | unknown | 2026-12-27 |
| HLT | $357.47 | 34,914,157 | Consumer Discretionary | large | unknown | 2026-12-27 |
| HON | $234.35 | 26,566,829 | Industrials | large | unknown | 2026-12-27 |
| HONA | $174.04 | 21,893,875 | Unknown | large | unknown | 2026-12-27 |
| HOOD | $76.62 | 45,512,361 | Unknown | large | unknown | 2026-12-27 |
| HPE | $50.95 | 31,906,924 | Information Technology | large | unknown | 2026-12-27 |
| HPQ | $32.95 | 24,327,548 | Information Technology | large | unknown | 2026-12-27 |
| HSY | $174.75 | 22,168,481 | Consumer Staples | large | unknown | 2026-12-27 |
| HUM | $435.46 | 27,667,020 | Health Care | large | unknown | 2026-12-27 |
| HWM | $249.77 | 24,720,332 | Industrials | large | unknown | 2026-12-27 |
| IBM | $284.54 | 67,282,849 | Information Technology | large | unknown | 2026-12-27 |
| ICE | $181.78 | 37,027,584 | Financials | large | unknown | 2026-12-27 |
| INTC | $57.08 | 165,361,211 | Information Technology | large | unknown | 2026-12-27 |
| INTU | $284.59 | 46,730,292 | Information Technology | large | unknown | 2026-12-27 |
| ISRG | $438.41 | 39,662,305 | Health Care | large | unknown | 2026-12-27 |
| JBL | $300.92 | 22,741,774 | Unknown | large | unknown | 2026-12-27 |
| JCI | $142.41 | 29,738,020 | Industrials | large | unknown | 2026-12-27 |
| JNJ | $257.65 | 69,082,005 | Health Care | large | unknown | 2026-12-27 |
| JPM | $311.52 | 83,223,038 | Financials | large | unknown | 2026-12-27 |
| KDP | $33.43 | 34,724,615 | Consumer Staples | large | unknown | 2026-12-27 |
| KHC | $24.58 | 21,938,287 | Consumer Staples | large | unknown | 2026-12-27 |
| KLAC | $138.62 | 60,926,227 | Information Technology | large | unknown | 2026-12-27 |
| KMB | $103.36 | 33,283,983 | Consumer Staples | large | unknown | 2026-12-27 |
| KMI | $34.07 | 25,281,647 | Energy | large | unknown | 2026-12-27 |
| KO | $94.14 | 84,487,785 | Consumer Staples | large | unknown | 2026-12-27 |
| LII | $356.25 | 21,853,825 | Unknown | large | unknown | 2026-12-27 |
| LIN | $508.48 | 42,904,413 | Materials | large | unknown | 2026-12-27 |
| LITE | $632.00 | 72,656,711 | Unknown | large | unknown | 2026-12-27 |
| LLY | $1349.45 | 143,243,187 | Health Care | large | unknown | 2026-12-27 |
| LMT | $624.62 | 22,275,948 | Industrials | large | unknown | 2026-12-27 |
| LNG | $314.66 | 53,576,299 | Unknown | large | unknown | 2026-12-27 |
| LOW | $219.38 | 28,633,021 | Consumer Discretionary | large | unknown | 2026-12-27 |
| LRCX | $179.16 | 75,873,528 | Information Technology | large | unknown | 2026-12-27 |
| LSCC | $185.15 | 51,067,969 | Unknown | mid | unknown | 2026-12-27 |
| LYV | $197.57 | 26,479,271 | Communication Services | large | unknown | 2026-12-27 |
| MA | $684.94 | 90,751,065 | Financials | large | unknown | 2026-12-27 |
| MAR | $403.30 | 32,299,123 | Unknown | large | unknown | 2026-12-27 |
| MCD | $287.14 | 41,825,530 | Consumer Discretionary | large | unknown | 2026-12-27 |
| MCHP | $67.33 | 35,369,874 | Information Technology | large | unknown | 2026-12-27 |
| MCK | $1093.34 | 34,565,311 | Health Care | large | unknown | 2026-12-27 |
| MDLZ | $63.91 | 33,780,938 | Consumer Staples | large | unknown | 2026-12-27 |
| MDT | $94.27 | 46,124,080 | Health Care | large | unknown | 2026-12-27 |
| META | $737.59 | 356,983,709 | Communication Services | large | unknown | 2026-12-27 |
| MLM | $566.00 | 32,597,894 | Materials | large | unknown | 2026-12-27 |
| MMM | $186.83 | 22,733,504 | Industrials | large | unknown | 2026-12-27 |
| MNST | $44.54 | 25,131,699 | Consumer Staples | large | unknown | 2026-12-27 |
| MO | $77.46 | 25,373,109 | Consumer Staples | large | unknown | 2026-12-27 |
| MP | $41.59 | 20,604,752 | Unknown | mid | unknown | 2026-12-27 |
| MPC | $366.05 | 38,680,441 | Energy | large | unknown | 2026-12-27 |
| MPWR | $1435.23 | 37,783,609 | Information Technology | large | unknown | 2026-12-27 |
| MRK | $138.86 | 51,387,979 | Health Care | large | unknown | 2026-12-27 |
| MRNA | $251.02 | 70,838,664 | Health Care | large | unknown | 2026-12-27 |
| MRSH | $214.22 | 25,045,305 | Unknown | large | unknown | 2026-12-27 |
| MRVL | $160.77 | 116,994,490 | Unknown | large | unknown | 2026-12-27 |
| MS | $168.77 | 60,425,098 | Financials | large | unknown | 2026-12-27 |
| MSFT | $466.79 | 368,341,058 | Information Technology | large | unknown | 2026-12-27 |
| MSI | $568.50 | 32,741,530 | Information Technology | large | unknown | 2026-12-27 |
| MU | $760.75 | 507,169,259 | Information Technology | large | unknown | 2026-12-27 |
| NEE | $83.95 | 48,707,404 | Utilities | large | unknown | 2026-12-27 |
| NEM | $108.62 | 24,288,901 | Materials | large | unknown | 2026-12-27 |
| NFLX | $65.60 | 129,692,809 | Communication Services | large | unknown | 2026-12-27 |
| NKE | $33.28 | 43,372,490 | Consumer Discretionary | large | unknown | 2026-12-27 |
| NOC | $582.08 | 20,599,756 | Industrials | large | unknown | 2026-12-27 |
| NOW | $80.21 | 63,423,461 | Information Technology | large | unknown | 2026-12-27 |
| NVDA | $141.85 | 773,374,696 | Information Technology | large | unknown | 2026-12-27 |
| NVT | $121.61 | 20,113,252 | Industrials | mid | unknown | 2026-12-27 |
| NXPI | $267.57 | 48,723,985 | Unknown | large | unknown | 2026-12-27 |
| OKTA | $230.45 | 42,904,175 | Information Technology | large | unknown | 2026-12-27 |
| ON | $69.04 | 27,177,234 | Information Technology | large | unknown | 2026-12-27 |
| ORCL | $119.98 | 111,379,925 | Information Technology | large | unknown | 2026-12-27 |
| ORLY | $89.69 | 28,083,831 | Consumer Discretionary | large | unknown | 2026-12-27 |
| OXY | $52.55 | 22,897,944 | Energy | large | unknown | 2026-12-27 |
| PANW | $500.86 | 135,923,165 | Unknown | large | unknown | 2026-12-27 |
| PCG | $15.00 | 23,905,690 | Utilities | large | unknown | 2026-12-27 |
| PEP | $141.90 | 44,591,320 | Consumer Staples | large | unknown | 2026-12-27 |
| PFE | $26.73 | 57,889,674 | Health Care | large | unknown | 2026-12-27 |
| PG | $176.37 | 61,944,091 | Consumer Staples | large | unknown | 2026-12-27 |
| PGR | $230.32 | 30,500,537 | Financials | large | unknown | 2026-12-27 |
| PH | $954.71 | 26,423,084 | Industrials | large | unknown | 2026-12-27 |
| PLTR | $208.21 | 91,185,718 | Unknown | large | unknown | 2026-12-27 |
| PM | $184.37 | 47,869,570 | Consumer Staples | large | unknown | 2026-12-27 |
| PNC | $203.09 | 21,104,663 | Financials | large | unknown | 2026-12-27 |
| PSX | $252.97 | 34,073,554 | Energy | large | unknown | 2026-12-27 |
| PWR | $668.10 | 53,897,975 | Industrials | large | unknown | 2026-12-27 |
| QCOM | $165.00 | 52,835,054 | Information Technology | large | unknown | 2026-12-27 |
| RCL | $309.18 | 31,562,635 | Consumer Discretionary | large | unknown | 2026-12-27 |
| RDDT | $115.39 | 20,637,762 | Unknown | large | unknown | 2026-12-27 |
| REGN | $1049.62 | 36,011,997 | Health Care | large | unknown | 2026-12-27 |
| RKT | $15.64 | 42,398,643 | Unknown | large | unknown | 2026-12-27 |
| ROIV | $43.60 | 20,149,716 | Unknown | large | unknown | 2026-12-27 |
| ROK | $404.02 | 21,744,117 | Industrials | large | unknown | 2026-12-27 |
| ROST | $193.79 | 34,198,558 | Consumer Discretionary | large | unknown | 2026-12-27 |
| RTX | $211.38 | 28,875,347 | Industrials | large | unknown | 2026-12-27 |
| SBUX | $106.66 | 37,060,125 | Consumer Discretionary | large | unknown | 2026-12-27 |
| SCHW | $95.61 | 44,320,138 | Financials | large | unknown | 2026-12-27 |
| SHW | $346.49 | 23,385,121 | Materials | large | unknown | 2026-12-27 |
| SLB | $47.03 | 35,377,152 | Energy | large | unknown | 2026-12-27 |
| SMCI | $27.68 | 34,578,401 | Information Technology | large | unknown | 2026-12-27 |
| SN | $245.72 | 29,218,318 | Unknown | large | unknown | 2026-12-27 |
| SNDK | $87.44 | 205,108,718 | Unknown | large | unknown | 2026-12-27 |
| SNPS | $425.39 | 51,884,643 | Information Technology | large | unknown | 2026-12-27 |
| SO | $94.36 | 23,141,494 | Utilities | large | unknown | 2026-12-27 |
| SPGI | $470.17 | 34,202,241 | Financials | large | unknown | 2026-12-27 |
| SRE | $79.32 | 22,353,539 | Utilities | large | unknown | 2026-12-27 |
| STX | $601.81 | 91,247,560 | Information Technology | large | unknown | 2026-12-27 |
| SYK | $299.08 | 38,677,749 | Health Care | large | unknown | 2026-12-27 |
| T | $24.45 | 48,914,490 | Communication Services | large | unknown | 2026-12-27 |
| TDG | $1298.44 | 26,632,512 | Industrials | large | unknown | 2026-12-27 |
| TEL | $220.32 | 21,090,236 | Information Technology | large | unknown | 2026-12-27 |
| TER | $220.40 | 27,708,791 | Information Technology | large | unknown | 2026-12-27 |
| TFC | $42.85 | 23,381,585 | Financials | large | unknown | 2026-12-27 |
| TGT | $158.00 | 27,929,733 | Consumer Discretionary | large | unknown | 2026-12-27 |
| TJX | $139.48 | 53,694,626 | Consumer Discretionary | large | unknown | 2026-12-27 |
| TLN | $439.69 | 20,734,398 | Unknown | mid | unknown | 2026-12-27 |
| TMO | $727.71 | 58,764,403 | Health Care | large | unknown | 2026-12-27 |
| TMUS | $172.84 | 32,149,075 | Communication Services | large | unknown | 2026-12-27 |
| TRGP | $316.46 | 24,113,379 | Unknown | large | unknown | 2026-12-27 |
| TRV | $385.67 | 22,051,464 | Financials | large | unknown | 2026-12-27 |
| TSCO | $36.55 | 21,593,376 | Consumer Discretionary | large | unknown | 2026-12-27 |
| TSLA | $393.40 | 311,384,934 | Consumer Discretionary | large | unknown | 2026-12-27 |
| TT | $397.37 | 34,985,814 | Industrials | large | unknown | 2026-12-27 |
| TTWO | $211.31 | 33,820,231 | Communication Services | large | unknown | 2026-12-27 |
| TWLO | $176.15 | 20,487,609 | Unknown | large | unknown | 2026-12-27 |
| TXN | $293.62 | 65,186,881 | Information Technology | large | unknown | 2026-12-27 |
| UBER | $61.68 | 66,076,414 | Unknown | large | unknown | 2026-12-27 |
| ULTA | $612.39 | 27,719,197 | Consumer Discretionary | large | unknown | 2026-12-27 |
| UNH | $350.42 | 87,605,243 | Health Care | large | unknown | 2026-12-27 |
| UNP | $290.04 | 47,218,677 | Industrials | large | unknown | 2026-12-27 |
| UPS | $115.10 | 28,701,929 | Industrials | large | unknown | 2026-12-27 |
| URI | $1139.54 | 38,293,058 | Industrials | large | unknown | 2026-12-27 |
| USB | $53.56 | 29,580,267 | Financials | large | unknown | 2026-12-27 |
| V | $447.39 | 116,950,348 | Financials | large | unknown | 2026-12-27 |
| VEEV | $274.50 | 20,820,834 | Unknown | large | unknown | 2026-12-27 |
| VLO | $365.60 | 37,365,230 | Energy | large | unknown | 2026-12-27 |
| VMC | $286.23 | 20,249,059 | Materials | large | unknown | 2026-12-27 |
| VRT | $185.59 | 43,041,824 | Unknown | large | unknown | 2026-12-27 |
| VRTX | $525.50 | 32,391,898 | Health Care | large | unknown | 2026-12-27 |
| VST | $148.86 | 28,075,423 | Utilities | large | unknown | 2026-12-27 |
| VZ | $51.31 | 56,248,038 | Communication Services | large | unknown | 2026-12-27 |
| WAT | $485.74 | 23,965,202 | Health Care | large | unknown | 2026-12-27 |
| WDC | $359.98 | 75,508,306 | Information Technology | large | unknown | 2026-12-27 |
| WELL | $266.57 | 35,935,151 | Real Estate | large | unknown | 2026-12-27 |
| WFC | $79.86 | 49,360,396 | Financials | large | unknown | 2026-12-27 |
| WM | $241.43 | 22,318,814 | Industrials | large | unknown | 2026-12-27 |
| WMB | $74.87 | 27,837,476 | Energy | large | unknown | 2026-12-27 |
| WMT | $124.69 | 102,406,865 | Consumer Staples | large | unknown | 2026-12-27 |
| XEL | $80.22 | 67,965,167 | Utilities | large | unknown | 2026-12-27 |
| XOM | $160.16 | 76,306,316 | Energy | large | unknown | 2026-12-27 |
