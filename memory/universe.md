---
screened_on: 2026-12-06
expires_on: 2026-12-13
total_passed: 276
total_rejected: 1222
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
| A | $184.32 | $25,983,963 | Health Care | large | unknown | 2026-12-06 |
| AAL | $12.24 | $29,237,643 | Industrials | mid | unknown | 2026-12-06 |
| AAPL | $345.73 | $472,886,294 | Information Technology | large | unknown | 2026-12-06 |
| ABBV | $289.35 | $72,578,070 | Health Care | large | unknown | 2026-12-06 |
| ABNB | $180.50 | $44,180,293 | Consumer Discretionary | large | unknown | 2026-12-06 |
| ABT | $103.81 | $44,246,494 | Health Care | large | unknown | 2026-12-06 |
| ACN | $256.64 | $57,382,689 | Information Technology | large | unknown | 2026-12-06 |
| ADBE | $218.59 | $30,535,255 | Information Technology | large | unknown | 2026-12-06 |
| ADI | $350.12 | $83,320,893 | Information Technology | large | unknown | 2026-12-06 |
| ADP | $320.04 | $26,368,222 | Industrials | large | unknown | 2026-12-06 |
| ADSK | $241.88 | $30,575,573 | Information Technology | large | unknown | 2026-12-06 |
| AJG | $290.77 | $26,775,299 | Financials | large | unknown | 2026-12-06 |
| AKAM | $108.80 | $31,552,807 | Information Technology | large | unknown | 2026-12-06 |
| ALL | $267.29 | $22,321,600 | Financials | large | unknown | 2026-12-06 |
| AMAT | $321.63 | $109,128,130 | Information Technology | large | unknown | 2026-12-06 |
| AMD | $450.68 | $567,940,144 | Information Technology | large | unknown | 2026-12-06 |
| AMGN | $485.43 | $38,613,155 | Health Care | large | unknown | 2026-12-06 |
| AMT | $187.78 | $23,080,848 | Real Estate | large | unknown | 2026-12-06 |
| AMZN | $254.41 | $468,546,002 | Consumer Discretionary | large | unknown | 2026-12-06 |
| ANET | $195.97 | $90,267,078 | Information Technology | large | unknown | 2026-12-06 |
| APH | $79.32 | $77,494,860 | Information Technology | large | unknown | 2026-12-06 |
| APO | $120.52 | $20,311,593 | Financials | large | unknown | 2026-12-06 |
| APP | $387.56 | $73,168,143 | Communication Services | large | unknown | 2026-12-06 |
| AVGO | $317.05 | $369,280,252 | Information Technology | large | unknown | 2026-12-06 |
| AXON | $367.25 | $34,241,714 | Industrials | large | unknown | 2026-12-06 |
| AXP | $308.98 | $42,047,029 | Financials | large | unknown | 2026-12-06 |
| AZO | $3145.78 | $37,073,251 | Consumer Discretionary | large | unknown | 2026-12-06 |
| BA | $169.46 | $47,421,292 | Industrials | large | unknown | 2026-12-06 |
| BAC | $46.75 | $117,079,358 | Financials | large | unknown | 2026-12-06 |
| BBY | $105.60 | $20,582,544 | Consumer Discretionary | large | unknown | 2026-12-06 |
| BDX | $217.52 | $21,936,039 | Health Care | large | unknown | 2026-12-06 |
| BIIB | $301.31 | $21,765,256 | Health Care | large | unknown | 2026-12-06 |
| BKNG | $150.46 | $41,667,705 | Consumer Discretionary | large | unknown | 2026-12-06 |
| BKR | $48.90 | $22,546,413 | Energy | large | unknown | 2026-12-06 |
| BLK | $1144.35 | $40,458,855 | Financials | large | unknown | 2026-12-06 |
| BMY | $64.87 | $30,195,081 | Health Care | large | unknown | 2026-12-06 |
| BRK.B | $581.46 | $82,934,441 | Financials | large | unknown | 2026-12-06 |
| BSX | $44.98 | $55,502,416 | Health Care | large | unknown | 2026-12-06 |
| BURL | $226.47 | $25,857,301 | Consumer Discretionary | mid | unknown | 2026-12-06 |
| BX | $121.88 | $24,746,137 | Financials | large | unknown | 2026-12-06 |
| C | $116.56 | $48,077,258 | Financials | large | unknown | 2026-12-06 |
| CAH | $269.79 | $27,701,902 | Health Care | large | unknown | 2026-12-06 |
| CARR | $56.04 | $20,586,538 | Industrials | large | unknown | 2026-12-06 |
| CAT | $586.53 | $94,314,982 | Industrials | large | unknown | 2026-12-06 |
| CB | $377.21 | $34,044,441 | Financials | large | unknown | 2026-12-06 |
| CBOE | $371.15 | $21,308,697 | Financials | large | unknown | 2026-12-06 |
| CCL | $29.00 | $30,120,104 | Consumer Discretionary | large | unknown | 2026-12-06 |
| CDE | $13.40 | $26,059,822 | Materials | mid | unknown | 2026-12-06 |
| CDNS | $292.53 | $31,984,107 | Information Technology | large | unknown | 2026-12-06 |
| CEG | $248.00 | $42,898,276 | Utilities | large | unknown | 2026-12-06 |
| CHTR | $150.10 | $23,512,942 | Communication Services | large | unknown | 2026-12-06 |
| CI | $273.87 | $28,213,924 | Health Care | large | unknown | 2026-12-06 |
| CIEN | $278.11 | $41,024,789 | Information Technology | large | unknown | 2026-12-06 |
| CL | $99.08 | $28,701,168 | Consumer Staples | large | unknown | 2026-12-06 |
| CMCSA | $24.44 | $43,999,954 | Communication Services | large | unknown | 2026-12-06 |
| CME | $319.54 | $29,150,521 | Financials | large | unknown | 2026-12-06 |
| CMG | $38.65 | $36,005,732 | Consumer Discretionary | large | unknown | 2026-12-06 |
| CMI | $443.91 | $35,993,216 | Industrials | large | unknown | 2026-12-06 |
| CNP | $41.86 | $21,039,641 | Utilities | large | unknown | 2026-12-06 |
| COF | $177.10 | $39,812,423 | Financials | large | unknown | 2026-12-06 |
| COHR | $244.20 | $98,802,391 | Information Technology | large | unknown | 2026-12-06 |
| COIN | $91.32 | $32,818,627 | Financials | large | unknown | 2026-12-06 |
| COP | $137.32 | $40,084,398 | Energy | large | unknown | 2026-12-06 |
| COR | $358.88 | $23,373,050 | Health Care | large | unknown | 2026-12-06 |
| COST | $1105.40 | $102,117,808 | Consumer Staples | large | unknown | 2026-12-06 |
| CPRT | $28.39 | $24,323,792 | Industrials | large | unknown | 2026-12-06 |
| CRH | $96.06 | $23,604,471 | Materials | large | unknown | 2026-12-06 |
| CRM | $180.00 | $76,565,182 | Information Technology | large | unknown | 2026-12-06 |
| CRWD | $267.36 | $113,027,568 | Information Technology | large | unknown | 2026-12-06 |
| CSCO | $109.48 | $88,735,639 | Information Technology | large | unknown | 2026-12-06 |
| CSX | $52.37 | $34,601,302 | Industrials | large | unknown | 2026-12-06 |
| CTAS | $222.49 | $30,456,751 | Industrials | large | unknown | 2026-12-06 |
| CVNA | $73.16 | $33,707,654 | Consumer Discretionary | large | unknown | 2026-12-06 |
| CVS | $86.07 | $70,085,562 | Health Care | large | unknown | 2026-12-06 |
| CVX | $212.30 | $47,744,863 | Energy | large | unknown | 2026-12-06 |
| D | $69.15 | $25,634,330 | Utilities | large | unknown | 2026-12-06 |
| DASH | $171.45 | $46,571,646 | Consumer Discretionary | large | unknown | 2026-12-06 |
| DDOG | $186.57 | $43,745,761 | Information Technology | large | unknown | 2026-12-06 |
| DE | $669.79 | $57,970,102 | Industrials | large | unknown | 2026-12-06 |
| DELL | $354.98 | $126,138,408 | Information Technology | large | unknown | 2026-12-06 |
| DG | $138.20 | $20,675,965 | Consumer Staples | large | unknown | 2026-12-06 |
| DHI | $149.60 | $20,163,908 | Consumer Discretionary | large | unknown | 2026-12-06 |
| DHR | $232.58 | $41,580,409 | Health Care | large | unknown | 2026-12-06 |
| DIS | $130.03 | $74,395,290 | Communication Services | large | unknown | 2026-12-06 |
| DLR | $169.48 | $23,724,027 | Real Estate | large | unknown | 2026-12-06 |
| DUK | $132.15 | $32,802,796 | Utilities | large | unknown | 2026-12-06 |
| DVN | $43.59 | $45,932,532 | Energy | large | unknown | 2026-12-06 |
| DXCM | $72.52 | $20,347,679 | Health Care | large | unknown | 2026-12-06 |
| EBAY | $108.04 | $31,555,593 | Consumer Discretionary | large | unknown | 2026-12-06 |
| ECL | $313.35 | $24,680,091 | Materials | large | unknown | 2026-12-06 |
| EL | $114.14 | $23,794,834 | Consumer Staples | large | unknown | 2026-12-06 |
| ELV | $389.04 | $37,614,688 | Health Care | large | unknown | 2026-12-06 |
| EMR | $167.00 | $26,381,729 | Industrials | large | unknown | 2026-12-06 |
| ENTG | $159.49 | $22,637,457 | Information Technology | mid | unknown | 2026-12-06 |
| EOG | $149.91 | $34,321,166 | Energy | large | unknown | 2026-12-06 |
| EQIX | $1014.39 | $35,534,375 | Real Estate | large | unknown | 2026-12-06 |
| EQT | $50.20 | $25,285,173 | Energy | large | unknown | 2026-12-06 |
| ETN | $342.73 | $55,582,957 | Industrials | large | unknown | 2026-12-06 |
| EW | $107.67 | $24,315,026 | Health Care | large | unknown | 2026-12-06 |
| EXC | $45.96 | $24,729,735 | Utilities | large | unknown | 2026-12-06 |
| EXPE | $258.24 | $25,924,399 | Consumer Discretionary | large | unknown | 2026-12-06 |
| F | $11.96 | $27,210,585 | Consumer Discretionary | large | unknown | 2026-12-06 |
| FANG | $182.33 | $38,318,345 | Energy | large | unknown | 2026-12-06 |
| FAST | $54.33 | $22,816,277 | Industrials | large | unknown | 2026-12-06 |
| FCX | $54.08 | $49,803,857 | Materials | large | unknown | 2026-12-06 |
| FICO | $653.41 | $22,601,825 | Information Technology | large | unknown | 2026-12-06 |
| FISV | $54.01 | $32,343,531 | Financials | large | unknown | 2026-12-06 |
| FITB | $49.58 | $26,759,752 | Financials | large | unknown | 2026-12-06 |
| FIX | $1182.40 | $38,024,109 | Industrials | large | unknown | 2026-12-06 |
| FN | $323.27 | $25,319,571 | Information Technology | mid | unknown | 2026-12-06 |
| FOXA | $68.36 | $22,794,318 | Communication Services | large | unknown | 2026-12-06 |
| FSLR | $149.62 | $21,996,722 | Information Technology | large | unknown | 2026-12-06 |
| FTNT | $178.26 | $33,914,709 | Information Technology | large | unknown | 2026-12-06 |
| GE | $336.64 | $65,493,584 | Industrials | large | unknown | 2026-12-06 |
| GEV | $783.97 | $144,314,709 | Industrials | large | unknown | 2026-12-06 |
| GILD | $174.82 | $38,504,667 | Health Care | large | unknown | 2026-12-06 |
| GLW | $112.97 | $42,906,997 | Information Technology | large | unknown | 2026-12-06 |
| GM | $84.38 | $21,066,208 | Consumer Discretionary | large | unknown | 2026-12-06 |
| GOOG | $281.67 | $235,245,733 | Communication Services | large | unknown | 2026-12-06 |
| GOOGL | $285.42 | $397,663,952 | Communication Services | large | unknown | 2026-12-06 |
| GS | $819.92 | $99,607,773 | Financials | large | unknown | 2026-12-06 |
| GWW | $1480.64 | $20,666,992 | Industrials | large | unknown | 2026-12-06 |
| HCA | $470.54 | $34,017,958 | Health Care | large | unknown | 2026-12-06 |
| HD | $356.83 | $72,357,518 | Consumer Discretionary | large | unknown | 2026-12-06 |
| HLT | $369.77 | $34,416,485 | Consumer Discretionary | large | unknown | 2026-12-06 |
| HON | $232.73 | $24,874,659 | Industrials | large | unknown | 2026-12-06 |
| HOOD | $69.07 | $50,696,209 | Financials | large | unknown | 2026-12-06 |
| HPE | $46.23 | $47,007,778 | Information Technology | large | unknown | 2026-12-06 |
| HPQ | $31.50 | $31,828,913 | Information Technology | large | unknown | 2026-12-06 |
| HSY | $178.28 | $25,309,012 | Consumer Staples | large | unknown | 2026-12-06 |
| HUM | $429.58 | $54,585,496 | Health Care | large | unknown | 2026-12-06 |
| HWM | $228.46 | $37,829,835 | Industrials | large | unknown | 2026-12-06 |
| IBM | $270.62 | $42,924,155 | Information Technology | large | unknown | 2026-12-06 |
| ICE | $176.47 | $40,763,110 | Financials | large | unknown | 2026-12-06 |
| INTC | $58.45 | $209,439,182 | Information Technology | large | unknown | 2026-12-06 |
| INTU | $276.79 | $53,072,123 | Information Technology | large | unknown | 2026-12-06 |
| IQV | $265.32 | $23,678,031 | Health Care | large | unknown | 2026-12-06 |
| ISRG | $421.75 | $47,162,093 | Health Care | large | unknown | 2026-12-06 |
| JCI | $144.26 | $33,818,265 | Industrials | large | unknown | 2026-12-06 |
| JHX | $28.31 | $25,724,119 | Materials | mid | unknown | 2026-12-06 |
| JNJ | $268.36 | $86,818,873 | Health Care | large | unknown | 2026-12-06 |
| JPM | $317.70 | $72,371,263 | Financials | large | unknown | 2026-12-06 |
| KDP | $35.15 | $54,239,006 | Consumer Staples | large | unknown | 2026-12-06 |
| KEYS | $291.65 | $25,714,145 | Information Technology | large | unknown | 2026-12-06 |
| KHC | $25.53 | $24,486,244 | Consumer Staples | large | unknown | 2026-12-06 |
| KKR | $94.80 | $20,819,313 | Financials | large | unknown | 2026-12-06 |
| KLAC | $145.69 | $75,827,122 | Information Technology | large | unknown | 2026-12-06 |
| KMB | $109.75 | $31,187,686 | Consumer Staples | large | unknown | 2026-12-06 |
| KMI | $33.23 | $27,763,420 | Energy | large | unknown | 2026-12-06 |
| KO | $95.71 | $107,125,161 | Consumer Staples | large | unknown | 2026-12-06 |
| KR | $70.28 | $20,655,385 | Consumer Staples | large | unknown | 2026-12-06 |
| LIN | $528.90 | $49,911,957 | Materials | large | unknown | 2026-12-06 |
| LITE | $577.84 | $91,773,167 | Information Technology | large | unknown | 2026-12-06 |
| LLY | $1423.51 | $160,414,874 | Health Care | large | unknown | 2026-12-06 |
| LMT | $626.83 | $27,894,153 | Industrials | large | unknown | 2026-12-06 |
| LOW | $239.50 | $37,259,185 | Consumer Discretionary | large | unknown | 2026-12-06 |
| LRCX | $196.41 | $114,399,058 | Information Technology | large | unknown | 2026-12-06 |
| LSCC | $144.01 | $29,914,901 | Information Technology | mid | unknown | 2026-12-06 |
| LYV | $191.58 | $25,563,312 | Communication Services | large | unknown | 2026-12-06 |
| MA | $667.85 | $110,395,894 | Financials | large | unknown | 2026-12-06 |
| MAR | $422.97 | $30,009,110 | Consumer Discretionary | large | unknown | 2026-12-06 |
| MCD | $284.64 | $56,742,921 | Consumer Discretionary | large | unknown | 2026-12-06 |
| MCHP | $62.44 | $42,806,604 | Information Technology | large | unknown | 2026-12-06 |
| MCK | $1073.05 | $40,234,301 | Health Care | large | unknown | 2026-12-06 |
| MDLZ | $66.54 | $40,131,447 | Consumer Staples | large | unknown | 2026-12-06 |
| MDT | $94.07 | $47,027,310 | Health Care | large | unknown | 2026-12-06 |
| META | $625.79 | $359,398,460 | Communication Services | large | unknown | 2026-12-06 |
| MKSI | $208.73 | $20,177,390 | Information Technology | mid | unknown | 2026-12-06 |
| MLM | $556.88 | $26,139,828 | Materials | large | unknown | 2026-12-06 |
| MMM | $191.93 | $30,103,713 | Industrials | large | unknown | 2026-12-06 |
| MNST | $45.15 | $29,515,324 | Consumer Staples | large | unknown | 2026-12-06 |
| MO | $79.28 | $27,356,008 | Consumer Staples | large | unknown | 2026-12-06 |
| MPC | $376.08 | $40,375,095 | Energy | large | unknown | 2026-12-06 |
| MPWR | $1340.09 | $54,764,657 | Information Technology | large | unknown | 2026-12-06 |
| MRK | $144.55 | $69,483,579 | Health Care | large | unknown | 2026-12-06 |
| MRNA | $253.30 | $78,090,620 | Health Care | large | unknown | 2026-12-06 |
| MRSH | $215.26 | $27,598,035 | Financials | large | unknown | 2026-12-06 |
| MS | $169.81 | $69,128,917 | Financials | large | unknown | 2026-12-06 |
| MSCI | $659.99 | $22,377,270 | Financials | large | unknown | 2026-12-06 |
| MSFT | $450.20 | $503,566,347 | Information Technology | large | unknown | 2026-12-06 |
| MSI | $566.88 | $36,614,609 | Information Technology | large | unknown | 2026-12-06 |
| MTZ | $181.03 | $20,549,080 | Industrials | mid | unknown | 2026-12-06 |
| MU | $727.43 | $577,223,001 | Information Technology | large | unknown | 2026-12-06 |
| NEE | $87.41 | $60,214,520 | Utilities | large | unknown | 2026-12-06 |
| NEM | $114.41 | $35,231,527 | Materials | large | unknown | 2026-12-06 |
| NFLX | $57.98 | $142,380,601 | Communication Services | large | unknown | 2026-12-06 |
| NKE | $34.76 | $52,351,496 | Consumer Discretionary | large | unknown | 2026-12-06 |
| NOC | $586.61 | $23,465,727 | Industrials | large | unknown | 2026-12-06 |
| NOW | $84.47 | $65,937,707 | Information Technology | large | unknown | 2026-12-06 |
| NSC | $338.63 | $21,615,567 | Industrials | large | unknown | 2026-12-06 |
| NTAP | $172.48 | $20,868,806 | Information Technology | large | unknown | 2026-12-06 |
| NVDA | $138.66 | $1,944,578,555 | Information Technology | large | unknown | 2026-12-06 |
| NVT | $112.09 | $23,016,480 | Industrials | mid | unknown | 2026-12-06 |
| NXPI | $268.60 | $55,538,711 | Information Technology | large | unknown | 2026-12-06 |
| O | $60.24 | $23,643,998 | Real Estate | large | unknown | 2026-12-06 |
| ON | $66.36 | $23,847,413 | Information Technology | large | unknown | 2026-12-06 |
| ORCL | $97.48 | $119,075,768 | Information Technology | large | unknown | 2026-12-06 |
| ORLY | $91.07 | $29,974,909 | Consumer Discretionary | large | unknown | 2026-12-06 |
| OXY | $54.57 | $38,399,918 | Energy | large | unknown | 2026-12-06 |
| PANW | $466.69 | $142,116,920 | Information Technology | large | unknown | 2026-12-06 |
| PCG | $14.56 | $21,647,988 | Utilities | large | unknown | 2026-12-06 |
| PEP | $138.19 | $46,701,622 | Consumer Staples | large | unknown | 2026-12-06 |
| PFE | $28.86 | $53,262,269 | Health Care | large | unknown | 2026-12-06 |
| PG | $175.87 | $69,695,963 | Consumer Staples | large | unknown | 2026-12-06 |
| PGR | $229.19 | $31,801,829 | Financials | large | unknown | 2026-12-06 |
| PH | $950.43 | $31,502,664 | Industrials | large | unknown | 2026-12-06 |
| PLTR | $177.95 | $111,823,704 | Information Technology | large | unknown | 2026-12-06 |
| PM | $190.59 | $72,740,335 | Consumer Staples | large | unknown | 2026-12-06 |
| PSX | $251.81 | $41,094,671 | Energy | large | unknown | 2026-12-06 |
| PWR | $654.85 | $60,049,622 | Industrials | large | unknown | 2026-12-06 |
| PYPL | $57.50 | $23,155,564 | Financials | large | unknown | 2026-12-06 |
| QCOM | $162.01 | $75,744,725 | Information Technology | large | unknown | 2026-12-06 |
| RCL | $329.63 | $28,223,770 | Consumer Discretionary | large | unknown | 2026-12-06 |
| REGN | $1019.45 | $38,337,277 | Health Care | large | unknown | 2026-12-06 |
| ROK | $402.89 | $25,218,551 | Industrials | large | unknown | 2026-12-06 |
| ROP | $492.64 | $21,212,905 | Information Technology | large | unknown | 2026-12-06 |
| ROST | $205.00 | $32,109,135 | Consumer Discretionary | large | unknown | 2026-12-06 |
| RSG | $251.28 | $20,118,273 | Industrials | large | unknown | 2026-12-06 |
| RTX | $206.11 | $28,682,300 | Industrials | large | unknown | 2026-12-06 |
| SBUX | $109.40 | $39,901,437 | Consumer Discretionary | large | unknown | 2026-12-06 |
| SCHW | $89.86 | $50,281,508 | Financials | large | unknown | 2026-12-06 |
| SHW | $362.51 | $30,126,592 | Materials | large | unknown | 2026-12-06 |
| SLB | $48.44 | $36,449,782 | Energy | large | unknown | 2026-12-06 |
| SMCI | $24.53 | $43,714,784 | Information Technology | large | unknown | 2026-12-06 |
| SNDK | $102.49 | $242,633,093 | Information Technology | large | unknown | 2026-12-06 |
| SNPS | $406.38 | $35,465,664 | Information Technology | large | unknown | 2026-12-06 |
| SO | $95.83 | $32,137,308 | Utilities | large | unknown | 2026-12-06 |
| SPGI | $469.16 | $28,151,552 | Financials | large | unknown | 2026-12-06 |
| STX | $542.66 | $125,492,065 | Information Technology | large | unknown | 2026-12-06 |
| SYK | $316.16 | $46,738,948 | Health Care | large | unknown | 2026-12-06 |
| T | $22.89 | $51,804,975 | Communication Services | large | unknown | 2026-12-06 |
| TDG | $1216.52 | $51,985,979 | Industrials | large | unknown | 2026-12-06 |
| TEL | $216.60 | $21,425,667 | Information Technology | large | unknown | 2026-12-06 |
| TER | $235.58 | $33,139,249 | Information Technology | large | unknown | 2026-12-06 |
| TFC | $46.07 | $22,784,859 | Financials | large | unknown | 2026-12-06 |
| TGT | $176.88 | $35,521,967 | Consumer Staples | large | unknown | 2026-12-06 |
| TJX | $138.86 | $63,867,687 | Consumer Discretionary | large | unknown | 2026-12-06 |
| TLN | $380.89 | $24,074,929 | Utilities | mid | unknown | 2026-12-06 |
| TMO | $706.07 | $71,391,837 | Health Care | large | unknown | 2026-12-06 |
| TMUS | $168.32 | $36,445,906 | Communication Services | large | unknown | 2026-12-06 |
| TRGP | $312.02 | $25,364,824 | Energy | large | unknown | 2026-12-06 |
| TRV | $407.74 | $22,261,641 | Financials | large | unknown | 2026-12-06 |
| TSCO | $37.38 | $29,103,416 | Consumer Discretionary | large | unknown | 2026-12-06 |
| TSLA | $410.61 | $310,297,480 | Consumer Discretionary | large | unknown | 2026-12-06 |
| TT | $422.34 | $40,355,716 | Industrials | large | unknown | 2026-12-06 |
| TTWO | $232.44 | $49,238,353 | Communication Services | large | unknown | 2026-12-06 |
| TXN | $282.22 | $89,345,036 | Information Technology | large | unknown | 2026-12-06 |
| UAL | $106.94 | $27,715,759 | Industrials | large | unknown | 2026-12-06 |
| UBER | $64.57 | $51,937,714 | Industrials | large | unknown | 2026-12-06 |
| ULTA | $673.74 | $20,561,801 | Consumer Discretionary | large | unknown | 2026-12-06 |
| UNH | $362.20 | $145,444,160 | Health Care | large | unknown | 2026-12-06 |
| UNP | $302.21 | $46,494,402 | Industrials | large | unknown | 2026-12-06 |
| UPS | $119.09 | $41,196,928 | Industrials | large | unknown | 2026-12-06 |
| URI | $1136.38 | $40,809,664 | Industrials | large | unknown | 2026-12-06 |
| USB | $56.71 | $30,040,265 | Financials | large | unknown | 2026-12-06 |
| V | $431.01 | $141,234,470 | Financials | large | unknown | 2026-12-06 |
| VEEV | $274.53 | $21,459,560 | Health Care | large | unknown | 2026-12-06 |
| VLO | $356.54 | $40,813,935 | Energy | large | unknown | 2026-12-06 |
| VRT | $191.50 | $67,188,710 | Industrials | large | unknown | 2026-12-06 |
| VRTX | $547.24 | $38,077,749 | Health Care | large | unknown | 2026-12-06 |
| VST | $129.06 | $27,820,584 | Utilities | large | unknown | 2026-12-06 |
| VZ | $48.45 | $50,512,795 | Communication Services | large | unknown | 2026-12-06 |
| WAT | $486.87 | $30,633,279 | Health Care | large | unknown | 2026-12-06 |
| WDAY | $173.46 | $21,402,998 | Information Technology | large | unknown | 2026-12-06 |
| WDC | $315.71 | $90,413,528 | Information Technology | large | unknown | 2026-12-06 |
| WEC | $119.33 | $20,872,940 | Utilities | large | unknown | 2026-12-06 |
| WELL | $254.30 | $36,637,149 | Real Estate | large | unknown | 2026-12-06 |
| WFC | $80.57 | $41,892,957 | Financials | large | unknown | 2026-12-06 |
| WM | $244.41 | $25,843,329 | Industrials | large | unknown | 2026-12-06 |
| WMB | $73.09 | $33,218,996 | Energy | large | unknown | 2026-12-06 |
| WMT | $126.75 | $117,596,564 | Consumer Staples | large | unknown | 2026-12-06 |
| WSM | $193.38 | $23,503,962 | Consumer Discretionary | large | unknown | 2026-12-06 |
| WWD | $365.63 | $21,954,128 | Industrials | mid | unknown | 2026-12-06 |
| XEL | $81.70 | $58,917,877 | Utilities | large | unknown | 2026-12-06 |
| XOM | $162.31 | $82,700,643 | Energy | large | unknown | 2026-12-06 |
| XYZ | $76.94 | $23,803,292 | Financials | large | unknown | 2026-12-06 |
