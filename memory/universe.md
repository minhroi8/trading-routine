---
screened_on: 2026-11-29
expires_on: 2026-12-06
total_passed: 308
total_rejected: 1187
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
| A | $180.28 | $28,024,684 | Health Care | large | unknown | 2026-11-29 |
| AAL | $12.81 | $30,709,159 | Industrials | mid | unknown | 2026-11-29 |
| AAPL | $358.57 | $567,077,101 | Information Technology | large | unknown | 2026-11-29 |
| ABBV | $291.79 | $79,635,204 | Health Care | large | unknown | 2026-11-29 |
| ABNB | $178.94 | $46,181,721 | Consumer Discretionary | large | unknown | 2026-11-29 |
| ABT | $108.09 | $48,188,752 | Health Care | large | unknown | 2026-11-29 |
| ACN | $241.98 | $61,889,108 | Information Technology | large | unknown | 2026-11-29 |
| ADBE | $234.67 | $34,679,350 | Information Technology | large | unknown | 2026-11-29 |
| ADI | $347.04 | $90,416,280 | Information Technology | large | unknown | 2026-11-29 |
| ADP | $319.50 | $26,807,411 | Industrials | large | unknown | 2026-11-29 |
| ADSK | $251.53 | $32,954,175 | Information Technology | large | unknown | 2026-11-29 |
| AEP | $127.65 | $22,355,768 | Utilities | large | unknown | 2026-11-29 |
| AJG | $292.50 | $32,934,772 | Financials | large | unknown | 2026-11-29 |
| AKAM | $90.56 | $29,650,749 | Information Technology | large | unknown | 2026-11-29 |
| ALL | $272.38 | $26,141,500 | Financials | large | unknown | 2026-11-29 |
| AMAT | $322.04 | $120,945,920 | Information Technology | large | unknown | 2026-11-29 |
| AMD | $423.80 | $633,592,173 | Information Technology | large | unknown | 2026-11-29 |
| AME | $230.32 | $23,811,358 | Industrials | large | unknown | 2026-11-29 |
| AMGN | $474.75 | $43,798,513 | Health Care | large | unknown | 2026-11-29 |
| AMT | $184.92 | $24,469,332 | Real Estate | large | unknown | 2026-11-29 |
| AMZN | $254.21 | $561,047,627 | Consumer Discretionary | large | unknown | 2026-11-29 |
| ANET | $174.70 | $99,404,570 | Information Technology | large | unknown | 2026-11-29 |
| AON | $348.79 | $21,448,057 | Financials | large | unknown | 2026-11-29 |
| APH | $75.25 | $83,469,665 | Information Technology | large | unknown | 2026-11-29 |
| APO | $123.00 | $25,859,870 | Financials | large | unknown | 2026-11-29 |
| APP | $398.65 | $82,688,844 | Information Technology | large | unknown | 2026-11-29 |
| ARES | $136.75 | $20,569,309 | Financials | large | unknown | 2026-11-29 |
| AVGO | $312.06 | $378,247,550 | Information Technology | large | unknown | 2026-11-29 |
| AXON | $363.38 | $34,392,484 | Industrials | large | unknown | 2026-11-29 |
| AXP | $316.38 | $46,262,765 | Financials | large | unknown | 2026-11-29 |
| AZO | $3399.86 | $35,360,736 | Consumer Discretionary | large | unknown | 2026-11-29 |
| BA | $167.21 | $53,800,401 | Industrials | large | unknown | 2026-11-29 |
| BAC | $49.14 | $136,833,221 | Financials | large | unknown | 2026-11-29 |
| BBY | $104.08 | $21,944,647 | Consumer Discretionary | large | unknown | 2026-11-29 |
| BDX | $219.48 | $28,346,228 | Health Care | large | unknown | 2026-11-29 |
| BKNG | $150.31 | $57,860,501 | Consumer Discretionary | large | unknown | 2026-11-29 |
| BKR | $47.48 | $26,143,544 | Energy | large | unknown | 2026-11-29 |
| BLK | $1167.48 | $44,746,576 | Financials | large | unknown | 2026-11-29 |
| BMY | $61.16 | $30,154,266 | Health Care | large | unknown | 2026-11-29 |
| BRK.B | $581.22 | $98,464,343 | Financials | large | unknown | 2026-11-29 |
| BSX | $45.32 | $64,084,926 | Health Care | large | unknown | 2026-11-29 |
| BURL | $252.72 | $27,869,298 | Consumer Discretionary | mid | unknown | 2026-11-29 |
| BX | $121.95 | $29,809,211 | Financials | large | unknown | 2026-11-29 |
| C | $115.69 | $50,097,421 | Financials | large | unknown | 2026-11-29 |
| CAH | $282.88 | $24,494,575 | Health Care | large | unknown | 2026-11-29 |
| CARR | $54.62 | $21,809,433 | Industrials | large | unknown | 2026-11-29 |
| CAT | $562.48 | $111,065,865 | Industrials | large | unknown | 2026-11-29 |
| CB | $380.88 | $33,788,514 | Financials | large | unknown | 2026-11-29 |
| CBOE | $350.80 | $24,032,200 | Financials | large | unknown | 2026-11-29 |
| CCL | $28.18 | $35,062,435 | Consumer Discretionary | large | unknown | 2026-11-29 |
| CDE | $12.77 | $24,704,842 | Materials | mid | unknown | 2026-11-29 |
| CDNS | $303.91 | $31,159,009 | Information Technology | large | unknown | 2026-11-29 |
| CEG | $238.06 | $49,228,223 | Utilities | large | unknown | 2026-11-29 |
| CHTR | $153.96 | $22,112,470 | Communication Services | large | unknown | 2026-11-29 |
| CI | $272.31 | $29,985,325 | Health Care | large | unknown | 2026-11-29 |
| CIEN | $256.72 | $48,762,203 | Information Technology | large | unknown | 2026-11-29 |
| CL | $99.79 | $31,783,193 | Consumer Staples | large | unknown | 2026-11-29 |
| CMCSA | $26.06 | $48,197,079 | Communication Services | large | unknown | 2026-11-29 |
| CME | $313.43 | $29,214,251 | Financials | large | unknown | 2026-11-29 |
| CMG | $37.34 | $40,038,220 | Consumer Discretionary | large | unknown | 2026-11-29 |
| CMI | $431.38 | $42,697,853 | Industrials | large | unknown | 2026-11-29 |
| CNC | $65.78 | $21,597,736 | Health Care | large | unknown | 2026-11-29 |
| CNP | $40.21 | $29,665,663 | Utilities | large | unknown | 2026-11-29 |
| COF | $185.16 | $44,925,826 | Financials | large | unknown | 2026-11-29 |
| COHR | $224.11 | $98,681,969 | Information Technology | large | unknown | 2026-11-29 |
| COIN | $106.93 | $38,818,004 | Financials | large | unknown | 2026-11-29 |
| COP | $136.60 | $47,148,054 | Energy | large | unknown | 2026-11-29 |
| COR | $354.10 | $29,277,228 | Health Care | large | unknown | 2026-11-29 |
| COST | $1098.22 | $107,339,165 | Consumer Staples | large | unknown | 2026-11-29 |
| CPRT | $33.20 | $24,250,820 | Industrials | large | unknown | 2026-11-29 |
| CRH | $98.09 | $26,185,750 | Materials | large | unknown | 2026-11-29 |
| CRL | $337.54 | $24,559,550 | Health Care | large | unknown | 2026-11-29 |
| CRM | $198.31 | $69,093,921 | Information Technology | large | unknown | 2026-11-29 |
| CRS | $264.38 | $21,873,362 | Industrials | mid | unknown | 2026-11-29 |
| CRWD | $217.00 | $105,721,309 | Information Technology | large | unknown | 2026-11-29 |
| CSCO | $97.08 | $85,852,805 | Information Technology | large | unknown | 2026-11-29 |
| CSX | $51.41 | $45,125,560 | Industrials | large | unknown | 2026-11-29 |
| CTAS | $228.37 | $23,498,190 | Industrials | large | unknown | 2026-11-29 |
| CVNA | $70.17 | $43,808,303 | Consumer Discretionary | large | unknown | 2026-11-29 |
| CVS | $82.65 | $77,417,864 | Health Care | large | unknown | 2026-11-29 |
| CVX | $212.59 | $54,436,525 | Energy | large | unknown | 2026-11-29 |
| D | $68.05 | $28,004,556 | Utilities | large | unknown | 2026-11-29 |
| DAL | $84.92 | $23,789,648 | Industrials | large | unknown | 2026-11-29 |
| DASH | $167.67 | $66,348,703 | Consumer Discretionary | large | unknown | 2026-11-29 |
| DDOG | $165.64 | $49,123,504 | Information Technology | large | unknown | 2026-11-29 |
| DE | $654.57 | $57,780,973 | Industrials | large | unknown | 2026-11-29 |
| DELL | $316.99 | $143,250,705 | Information Technology | large | unknown | 2026-11-29 |
| DHI | $156.72 | $22,798,880 | Consumer Discretionary | large | unknown | 2026-11-29 |
| DHR | $228.68 | $43,957,090 | Health Care | large | unknown | 2026-11-29 |
| DIS | $127.41 | $66,035,477 | Communication Services | large | unknown | 2026-11-29 |
| DLR | $167.40 | $29,355,591 | Real Estate | large | unknown | 2026-11-29 |
| DLTR | $148.46 | $20,491,166 | Consumer Staples | large | unknown | 2026-11-29 |
| DOCN | $73.48 | $20,124,931 | Information Technology | mid | unknown | 2026-11-29 |
| DT | $47.49 | $22,688,332 | Information Technology | mid | unknown | 2026-11-29 |
| DUK | $131.99 | $36,136,574 | Utilities | large | unknown | 2026-11-29 |
| DVN | $42.87 | $46,275,792 | Energy | large | unknown | 2026-11-29 |
| EBAY | $113.41 | $29,694,018 | Consumer Discretionary | large | unknown | 2026-11-29 |
| ECL | $311.83 | $30,368,308 | Materials | large | unknown | 2026-11-29 |
| EL | $112.05 | $25,690,437 | Consumer Staples | large | unknown | 2026-11-29 |
| ELV | $393.59 | $38,006,079 | Health Care | large | unknown | 2026-11-29 |
| EMR | $162.19 | $28,771,913 | Industrials | large | unknown | 2026-11-29 |
| ENTG | $136.46 | $24,226,788 | Information Technology | mid | unknown | 2026-11-29 |
| EOG | $148.85 | $35,088,001 | Energy | large | unknown | 2026-11-29 |
| EQIX | $985.22 | $42,659,617 | Real Estate | large | unknown | 2026-11-29 |
| EQT | $51.90 | $26,273,628 | Energy | large | unknown | 2026-11-29 |
| ETN | $326.30 | $71,681,843 | Industrials | large | unknown | 2026-11-29 |
| ETR | $107.97 | $20,407,284 | Utilities | large | unknown | 2026-11-29 |
| EW | $106.02 | $31,862,133 | Health Care | large | unknown | 2026-11-29 |
| EXC | $46.69 | $29,656,381 | Utilities | large | unknown | 2026-11-29 |
| EXPE | $246.66 | $34,639,276 | Consumer Discretionary | large | unknown | 2026-11-29 |
| F | $12.33 | $24,809,024 | Consumer Discretionary | large | unknown | 2026-11-29 |
| FANG | $182.17 | $37,110,758 | Energy | large | unknown | 2026-11-29 |
| FAST | $53.38 | $21,941,469 | Industrials | large | unknown | 2026-11-29 |
| FCX | $50.78 | $53,877,793 | Materials | large | unknown | 2026-11-29 |
| FDX | $311.46 | $34,175,251 | Industrials | large | unknown | 2026-11-29 |
| FICO | $709.04 | $26,017,719 | Information Technology | large | unknown | 2026-11-29 |
| FIS | $28.23 | $24,429,949 | Financials | large | unknown | 2026-11-29 |
| FISV | $61.53 | $43,665,350 | Financials | large | unknown | 2026-11-29 |
| FITB | $52.14 | $27,589,293 | Financials | large | unknown | 2026-11-29 |
| FIX | $1128.48 | $50,619,979 | Industrials | large | unknown | 2026-11-29 |
| FN | $308.06 | $28,663,101 | Information Technology | mid | unknown | 2026-11-29 |
| FOXA | $65.65 | $27,272,853 | Communication Services | large | unknown | 2026-11-29 |
| FSLR | $149.44 | $28,584,877 | Information Technology | large | unknown | 2026-11-29 |
| FTNT | $139.51 | $32,625,767 | Information Technology | large | unknown | 2026-11-29 |
| GD | $363.35 | $21,917,789 | Industrials | large | unknown | 2026-11-29 |
| GE | $324.39 | $76,075,358 | Industrials | large | unknown | 2026-11-29 |
| GEV | $736.75 | $162,582,724 | Industrials | large | unknown | 2026-11-29 |
| GILD | $177.15 | $46,569,898 | Health Care | large | unknown | 2026-11-29 |
| GIS | $35.86 | $20,162,305 | Consumer Staples | large | unknown | 2026-11-29 |
| GKOS | $264.11 | $20,501,458 | Health Care | mid | unknown | 2026-11-29 |
| GLW | $105.22 | $56,199,630 | Information Technology | large | unknown | 2026-11-29 |
| GM | $85.31 | $24,476,608 | Consumer Discretionary | large | unknown | 2026-11-29 |
| GOOG | $272.28 | $242,926,184 | Communication Services | large | unknown | 2026-11-29 |
| GOOGL | $274.71 | $420,956,101 | Communication Services | large | unknown | 2026-11-29 |
| GPN | $97.19 | $25,053,039 | Financials | large | unknown | 2026-11-29 |
| GS | $813.10 | $98,531,210 | Financials | large | unknown | 2026-11-29 |
| GWW | $1430.42 | $28,467,542 | Industrials | large | unknown | 2026-11-29 |
| HAL | $32.43 | $20,687,373 | Energy | large | unknown | 2026-11-29 |
| HCA | $500.64 | $37,338,096 | Health Care | large | unknown | 2026-11-29 |
| HD | $362.21 | $79,507,176 | Consumer Discretionary | large | unknown | 2026-11-29 |
| HLT | $370.12 | $39,816,612 | Consumer Discretionary | large | unknown | 2026-11-29 |
| HON | $228.50 | $23,307,036 | Industrials | large | unknown | 2026-11-29 |
| HOOD | $67.93 | $53,466,325 | Financials | large | unknown | 2026-11-29 |
| HPE | $42.86 | $52,590,722 | Information Technology | large | unknown | 2026-11-29 |
| HPQ | $32.15 | $34,049,931 | Information Technology | large | unknown | 2026-11-29 |
| HSY | $182.49 | $22,700,516 | Consumer Staples | large | unknown | 2026-11-29 |
| HUBS | $207.29 | $20,715,789 | Information Technology | mid | unknown | 2026-11-29 |
| HUM | $405.36 | $55,356,500 | Health Care | large | unknown | 2026-11-29 |
| HWM | $217.38 | $48,349,079 | Industrials | large | unknown | 2026-11-29 |
| IBKR | $78.22 | $22,610,317 | Financials | large | unknown | 2026-11-29 |
| IBM | $248.03 | $36,596,706 | Information Technology | large | unknown | 2026-11-29 |
| ICE | $178.30 | $36,788,749 | Financials | large | unknown | 2026-11-29 |
| IDXX | $718.75 | $26,537,676 | Health Care | large | unknown | 2026-11-29 |
| INTC | $57.08 | $294,861,199 | Information Technology | large | unknown | 2026-11-29 |
| INTU | $272.26 | $56,024,789 | Information Technology | large | unknown | 2026-11-29 |
| IQV | $249.58 | $24,871,006 | Health Care | large | unknown | 2026-11-29 |
| ISRG | $430.09 | $61,614,425 | Health Care | large | unknown | 2026-11-29 |
| JCI | $137.54 | $42,289,569 | Industrials | large | unknown | 2026-11-29 |
| JHX | $29.10 | $27,600,383 | Materials | mid | unknown | 2026-11-29 |
| JNJ | $275.62 | $91,865,018 | Health Care | large | unknown | 2026-11-29 |
| JPM | $323.36 | $82,222,777 | Financials | large | unknown | 2026-11-29 |
| KDP | $35.45 | $67,284,615 | Consumer Staples | large | unknown | 2026-11-29 |
| KEYS | $278.30 | $28,120,794 | Information Technology | large | unknown | 2026-11-29 |
| KHC | $26.52 | $26,196,447 | Consumer Staples | large | unknown | 2026-11-29 |
| KKR | $95.82 | $22,238,342 | Financials | large | unknown | 2026-11-29 |
| KLAC | $141.13 | $84,617,191 | Information Technology | large | unknown | 2026-11-29 |
| KMB | $109.08 | $36,910,410 | Consumer Staples | large | unknown | 2026-11-29 |
| KMI | $32.09 | $29,273,813 | Energy | large | unknown | 2026-11-29 |
| KO | $97.52 | $113,231,560 | Consumer Staples | large | unknown | 2026-11-29 |
| KR | $69.40 | $20,470,321 | Consumer Staples | large | unknown | 2026-11-29 |
| LHX | $265.63 | $23,537,288 | Industrials | large | unknown | 2026-11-29 |
| LIN | $532.51 | $51,840,563 | Materials | large | unknown | 2026-11-29 |
| LITE | $514.36 | $145,727,928 | Information Technology | large | unknown | 2026-11-29 |
| LLY | $1393.87 | $186,590,567 | Health Care | large | unknown | 2026-11-29 |
| LMT | $605.86 | $34,412,038 | Industrials | large | unknown | 2026-11-29 |
| LOW | $236.53 | $40,569,390 | Consumer Discretionary | large | unknown | 2026-11-29 |
| LRCX | $192.74 | $131,031,362 | Information Technology | large | unknown | 2026-11-29 |
| LSCC | $103.73 | $22,392,939 | Information Technology | mid | unknown | 2026-11-29 |
| LYV | $182.75 | $26,591,933 | Communication Services | large | unknown | 2026-11-29 |
| MA | $667.22 | $123,102,667 | Financials | large | unknown | 2026-11-29 |
| MAR | $420.96 | $34,641,911 | Consumer Discretionary | large | unknown | 2026-11-29 |
| MCD | $282.73 | $63,000,128 | Consumer Discretionary | large | unknown | 2026-11-29 |
| MCHP | $60.36 | $47,183,750 | Information Technology | large | unknown | 2026-11-29 |
| MCK | $1076.02 | $46,317,922 | Health Care | large | unknown | 2026-11-29 |
| MCO | $487.86 | $22,838,618 | Financials | large | unknown | 2026-11-29 |
| MDLZ | $67.76 | $44,373,233 | Consumer Staples | large | unknown | 2026-11-29 |
| MDT | $95.44 | $44,378,296 | Health Care | large | unknown | 2026-11-29 |
| META | $630.00 | $415,577,562 | Communication Services | large | unknown | 2026-11-29 |
| MKSI | $189.79 | $23,236,120 | Information Technology | mid | unknown | 2026-11-29 |
| MLM | $541.38 | $30,629,778 | Materials | large | unknown | 2026-11-29 |
| MMM | $191.17 | $34,510,819 | Industrials | large | unknown | 2026-11-29 |
| MNST | $42.67 | $32,579,046 | Consumer Staples | large | unknown | 2026-11-29 |
| MO | $76.90 | $29,528,109 | Consumer Staples | large | unknown | 2026-11-29 |
| MPC | $360.10 | $47,477,050 | Energy | large | unknown | 2026-11-29 |
| MPWR | $1272.28 | $68,476,584 | Information Technology | large | unknown | 2026-11-29 |
| MRK | $141.40 | $70,128,545 | Health Care | large | unknown | 2026-11-29 |
| MRNA | $228.77 | $71,991,433 | Health Care | large | unknown | 2026-11-29 |
| MRSH | $218.12 | $27,872,140 | Financials | large | unknown | 2026-11-29 |
| MS | $171.04 | $76,064,790 | Financials | large | unknown | 2026-11-29 |
| MSCI | $636.98 | $23,544,969 | Financials | large | unknown | 2026-11-29 |
| MSFT | $492.66 | $556,063,268 | Information Technology | large | unknown | 2026-11-29 |
| MSI | $545.08 | $39,626,468 | Information Technology | large | unknown | 2026-11-29 |
| MTD | $1683.65 | $21,275,841 | Health Care | large | unknown | 2026-11-29 |
| MTSI | $209.92 | $21,133,181 | Information Technology | mid | unknown | 2026-11-29 |
| MTZ | $157.46 | $21,889,915 | Industrials | mid | unknown | 2026-11-29 |
| MU | $644.56 | $657,735,476 | Information Technology | large | unknown | 2026-11-29 |
| NEE | $84.95 | $79,440,984 | Utilities | large | unknown | 2026-11-29 |
| NEM | $106.90 | $38,297,822 | Materials | large | unknown | 2026-11-29 |
| NFLX | $60.98 | $149,268,421 | Communication Services | large | unknown | 2026-11-29 |
| NKE | $37.34 | $56,816,041 | Consumer Discretionary | large | unknown | 2026-11-29 |
| NOC | $560.61 | $28,451,397 | Industrials | large | unknown | 2026-11-29 |
| NOW | $92.89 | $83,294,961 | Information Technology | large | unknown | 2026-11-29 |
| NSC | $327.75 | $21,050,674 | Industrials | large | unknown | 2026-11-29 |
| NVDA | $150.60 | $2,030,262,913 | Information Technology | large | unknown | 2026-11-29 |
| NVT | $107.60 | $23,425,743 | Industrials | mid | unknown | 2026-11-29 |
| NXPI | $253.68 | $63,916,070 | Information Technology | large | unknown | 2026-11-29 |
| O | $60.55 | $24,925,374 | Real Estate | large | unknown | 2026-11-29 |
| ON | $66.29 | $29,459,037 | Information Technology | large | unknown | 2026-11-29 |
| ORCL | $107.30 | $170,013,333 | Information Technology | large | unknown | 2026-11-29 |
| ORLY | $96.28 | $28,576,684 | Consumer Discretionary | large | unknown | 2026-11-29 |
| OXY | $54.16 | $44,310,918 | Energy | large | unknown | 2026-11-29 |
| PANW | $366.81 | $126,778,759 | Information Technology | large | unknown | 2026-11-29 |
| PEP | $144.61 | $53,175,310 | Consumer Staples | large | unknown | 2026-11-29 |
| PFE | $28.54 | $63,800,835 | Health Care | large | unknown | 2026-11-29 |
| PG | $172.81 | $80,870,170 | Consumer Staples | large | unknown | 2026-11-29 |
| PGR | $239.02 | $32,258,345 | Financials | large | unknown | 2026-11-29 |
| PH | $913.04 | $41,135,017 | Industrials | large | unknown | 2026-11-29 |
| PLTR | $172.03 | $131,337,943 | Information Technology | large | unknown | 2026-11-29 |
| PM | $187.59 | $72,340,284 | Consumer Staples | large | unknown | 2026-11-29 |
| PPL | $35.40 | $23,900,910 | Utilities | large | unknown | 2026-11-29 |
| PSX | $242.24 | $53,571,929 | Energy | large | unknown | 2026-11-29 |
| PWR | $580.60 | $67,938,842 | Industrials | large | unknown | 2026-11-29 |
| PYPL | $59.16 | $25,483,701 | Financials | large | unknown | 2026-11-29 |
| QCOM | $179.61 | $88,393,661 | Information Technology | large | unknown | 2026-11-29 |
| RCL | $315.88 | $32,774,002 | Consumer Discretionary | large | unknown | 2026-11-29 |
| REGN | $991.45 | $48,619,491 | Health Care | large | unknown | 2026-11-29 |
| RMD | $243.24 | $21,950,366 | Health Care | large | unknown | 2026-11-29 |
| ROK | $394.76 | $28,765,440 | Industrials | large | unknown | 2026-11-29 |
| ROP | $484.33 | $26,413,078 | Information Technology | large | unknown | 2026-11-29 |
| ROST | $223.99 | $31,066,185 | Consumer Discretionary | large | unknown | 2026-11-29 |
| RSG | $253.35 | $21,265,075 | Industrials | large | unknown | 2026-11-29 |
| RTX | $198.27 | $35,292,678 | Industrials | large | unknown | 2026-11-29 |
| SBUX | $108.80 | $42,759,928 | Consumer Discretionary | large | unknown | 2026-11-29 |
| SCHW | $94.11 | $49,289,855 | Financials | large | unknown | 2026-11-29 |
| SHW | $363.36 | $34,085,896 | Materials | large | unknown | 2026-11-29 |
| SITM | $412.61 | $21,375,788 | Information Technology | mid | unknown | 2026-11-29 |
| SLB | $49.63 | $41,722,843 | Energy | large | unknown | 2026-11-29 |
| SMCI | $23.80 | $52,865,186 | Information Technology | large | unknown | 2026-11-29 |
| SMTC | $97.66 | $23,268,369 | Information Technology | mid | unknown | 2026-11-29 |
| SN | $236.66 | $26,846,906 | Consumer Discretionary | mid | unknown | 2026-11-29 |
| SNDK | $85.00 | $277,708,156 | Information Technology | large | unknown | 2026-11-29 |
| SNPS | $419.83 | $37,716,502 | Information Technology | large | unknown | 2026-11-29 |
| SO | $94.98 | $41,039,037 | Utilities | large | unknown | 2026-11-29 |
| SPGI | $461.04 | $32,902,795 | Financials | large | unknown | 2026-11-29 |
| SRE | $79.08 | $20,928,483 | Utilities | large | unknown | 2026-11-29 |
| STX | $509.59 | $135,911,447 | Information Technology | large | unknown | 2026-11-29 |
| SYF | $69.78 | $21,360,024 | Financials | large | unknown | 2026-11-29 |
| SYK | $334.23 | $60,884,054 | Health Care | large | unknown | 2026-11-29 |
| T | $23.25 | $60,801,540 | Communication Services | large | unknown | 2026-11-29 |
| TDG | $1172.86 | $60,708,140 | Industrials | large | unknown | 2026-11-29 |
| TEL | $217.84 | $21,632,822 | Information Technology | large | unknown | 2026-11-29 |
| TER | $222.96 | $42,507,831 | Information Technology | large | unknown | 2026-11-29 |
| TFC | $48.51 | $24,911,805 | Financials | large | unknown | 2026-11-29 |
| TGT | $171.98 | $35,793,107 | Consumer Staples | large | unknown | 2026-11-29 |
| TJX | $143.69 | $58,769,844 | Consumer Discretionary | large | unknown | 2026-11-29 |
| TLN | $358.84 | $28,039,827 | Utilities | mid | unknown | 2026-11-29 |
| TMO | $683.19 | $77,723,356 | Health Care | large | unknown | 2026-11-29 |
| TMUS | $170.21 | $42,791,021 | Communication Services | large | unknown | 2026-11-29 |
| TOST | $34.69 | $21,546,696 | Financials | mid | unknown | 2026-11-29 |
| TPR | $127.96 | $22,059,527 | Consumer Discretionary | large | unknown | 2026-11-29 |
| TRGP | $280.62 | $26,436,351 | Energy | large | unknown | 2026-11-29 |
| TRV | $407.26 | $23,571,984 | Financials | large | unknown | 2026-11-29 |
| TSCO | $40.00 | $27,769,650 | Consumer Discretionary | large | unknown | 2026-11-29 |
| TSLA | $400.30 | $356,286,011 | Consumer Discretionary | large | unknown | 2026-11-29 |
| TT | $406.33 | $44,909,033 | Industrials | large | unknown | 2026-11-29 |
| TTWO | $230.31 | $47,727,582 | Communication Services | large | unknown | 2026-11-29 |
| TXN | $282.20 | $106,109,989 | Information Technology | large | unknown | 2026-11-29 |
| TYL | $422.51 | $22,455,796 | Information Technology | large | unknown | 2026-11-29 |
| UAL | $108.08 | $33,464,443 | Industrials | large | unknown | 2026-11-29 |
| UBER | $66.79 | $62,480,722 | Industrials | large | unknown | 2026-11-29 |
| UNH | $351.91 | $149,047,662 | Health Care | large | unknown | 2026-11-29 |
| UNP | $298.09 | $48,578,097 | Industrials | large | unknown | 2026-11-29 |
| UPS | $112.56 | $37,948,405 | Industrials | large | unknown | 2026-11-29 |
| URI | $1043.42 | $43,525,206 | Industrials | large | unknown | 2026-11-29 |
| USB | $59.37 | $30,266,937 | Financials | large | unknown | 2026-11-29 |
| V | $430.04 | $165,902,114 | Financials | large | unknown | 2026-11-29 |
| VEEV | $271.51 | $21,119,167 | Health Care | large | unknown | 2026-11-29 |
| VLO | $329.14 | $50,216,431 | Energy | large | unknown | 2026-11-29 |
| VRT | $178.87 | $83,830,702 | Industrials | large | unknown | 2026-11-29 |
| VRTX | $534.52 | $46,638,505 | Health Care | large | unknown | 2026-11-29 |
| VST | $122.77 | $37,498,593 | Utilities | large | unknown | 2026-11-29 |
| VZ | $47.60 | $54,952,222 | Communication Services | large | unknown | 2026-11-29 |
| WAT | $461.69 | $35,067,508 | Health Care | large | unknown | 2026-11-29 |
| WDAY | $182.00 | $20,672,614 | Information Technology | large | unknown | 2026-11-29 |
| WDC | $292.05 | $101,129,834 | Information Technology | large | unknown | 2026-11-29 |
| WEC | $119.09 | $22,841,980 | Utilities | large | unknown | 2026-11-29 |
| WELL | $249.50 | $41,821,821 | Real Estate | large | unknown | 2026-11-29 |
| WFC | $82.30 | $55,210,915 | Financials | large | unknown | 2026-11-29 |
| WM | $246.37 | $25,544,315 | Industrials | large | unknown | 2026-11-29 |
| WMB | $67.23 | $41,542,641 | Energy | large | unknown | 2026-11-29 |
| WMT | $133.13 | $128,422,435 | Consumer Staples | large | unknown | 2026-11-29 |
| WSM | $212.75 | $22,069,228 | Consumer Discretionary | large | unknown | 2026-11-29 |
| WWD | $351.45 | $21,321,809 | Industrials | mid | unknown | 2026-11-29 |
| XEL | $81.50 | $54,042,800 | Utilities | large | unknown | 2026-11-29 |
| XOM | $160.48 | $94,567,419 | Energy | large | unknown | 2026-11-29 |
| XYZ | $77.68 | $28,726,351 | Financials | large | unknown | 2026-11-29 |
| YUM | $166.84 | $21,024,188 | Consumer Discretionary | large | unknown | 2026-11-29 |
| ZBRA | $330.80 | $20,067,130 | Information Technology | large | unknown | 2026-11-29 |
