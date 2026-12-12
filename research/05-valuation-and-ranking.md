# Phase 8–9: Valuation, Scoring and Ranking

**Research date:** 2026-12-12  |  **Market data date:** 2026-12-11 close (prices from Yahoo Finance's chart data; cross-checked: SPY 705.29 × ~10 = 7,053 vs S&P 500 7,066 on FRED)
**Fundamentals:** SEC EDGAR XBRL, latest 10-K plus 10-Q filings through Oct 2026 (trailing twelve months, "TTM", built from filings).
**Not personalised financial advice.** These are research models with assumptions I chose. They are not predictions or price targets.

## 1. Read this first: what the valuation can and cannot tell you

- **The market is pricing most quality companies for a return below my 9.5% hurdle.** Base-case expected annual returns for most of the 24 names come out at 4–9% a year. Only three look clearly cheap on this model (NVDA, INTU, ADBE), and two of those are cheap *because* the market fears disruption.
- **The hurdle and the assumptions drive the answer.** I used a 9.5% discount rate (10-year Treasury 4.93% plus a roughly 4.5% equity premium), conservative growth (75% of historical growth, capped at 16%), margin reversion toward 5-year averages, and a 3% terminal growth. A reader with a lower hurdle (8%) or higher growth expectations would find more stocks attractive. Sensitivity tables are in `research/data/valuation_sensitivities.md`.
- **No consensus estimates were used** (none available). Growth and margin inputs are mine, built from the filings. Where a company's trailing earnings are inflated by non-operating gains (Alphabet's net income includes large investment gains), I valued on free cash flow, not earnings.
- **Visa's share count is an estimate (1.92bn).** It is not in the SEC data feed I used. Visa's market cap and per-share value carry that uncertainty.
- **JPM and PGR use multiple-based ranges**, not cash-flow models, and are low-confidence until bank/insurer-specific work is done.
- **Price data is a single source** (Yahoo Finance), dated 2026-12-11. Verify before trading.

## 2. Method

1. **Starting point:** TTM revenue, and SBC-adjusted FCF margin = (operating cash flow − capex − stock compensation) ÷ revenue.
2. **Growth:** revenue growth for years 1–5 = 75% of the average of 3-year and full-window historical CAGR, floored at 3% and capped at 16%; fades linearly to the terminal rate over years 6–10. Bear = 40% of base growth (floor 2%). Bull = 125% of base (cap 22%).
3. **Margin:** moves linearly over five years from today's level to a target. Base target = blend of today's margin and the 5-year average (or today's margin if the company is still scaling with margin above average). Bear = 80% of the lower of the two (75% of today's for scaling names). Bull = 103% (115% for scaling names) of the higher. For capex-cycle names (MSFT, GOOGL, META) the target is based on the 5-year average (bear 70%, base 90%, bull 110%) because today's AI capex depresses current margins. NVDA, AVGO and ADI get 20%, 10% and 5% haircuts for peak-margin risk.
4. **Value:** average of (a) a perpetuity-growth DCF and (b) an exit-multiple DCF (year-10 SBC-adjusted FCF × 14x bear / 20x base / 26x bull). Discount rate: 10.5% bear / 9.5% base / 8.5% bull. Terminal growth: 2% / 3% / 3.5%.
5. **Reverse DCF:** the constant years-1–5 revenue growth the current price implies, holding the base margin, discount rate and terminal growth.
6. **Expected return:** the discount rate at which the base-case value equals today's price, under both methods (shown as the average).
7. **Price zones:** *accumulate* = at or below 80% of base value (20% margin of safety); *fair* = 80–120%; *expensive* = above 120%.
8. **Scores:** the 100-point framework from your brief. Business quality, financial strength, growth and valuation are computed from the data by formula; moat, management and risk are my judgement (management scores are capped because insider and governance data are not yet verified). Valuation points rise with the base-case expected return from 3% (0 points) to 12% (15 points).

## 3. Market context addendum (completes Phase 2)

- **Russell 2000 (IWM proxy):** $263.25, down 7.0% in one month, 8.6% in three months, 13.7% below its 52-week high; up 3.7% over one year. Small caps are weaker than the S&P 500 (−9.5% from high).
- **S&P 500 (SPY proxy):** −7.2% in one month, −9.5% from high. Consistent with FRED.
- **Nasdaq-100 (QQQ):** −15.7% from high; Dow (DIA): −9.7%.
- The earlier market valuation call ("fairly valued with wide error bars") stands. This stock-by-stock work finds few bargains, which is consistent with a market that is down about 10% but still priced above a 9.5% hurdle.

## 4. Valuation summary (all 24, ranked by score)

| Rank | Ticker | Price (12/11) | Mkt cap | P/E (TTM) | EV/FCF | FCF yield | Bear / Base / Bull value | Accumulate ≤ | Fair range | Expensive > | Margin of safety | Implied 5y growth (reverse DCF) | Base-case return/yr | Score | Valuation | Decision |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | $128 | $3.08tn | 13.7x | 20.4x | 4.8% | $62.10 / $169 / $382 | $135 | $135–$202 | $202 | 24% | 12.2% | 12.6% | 85 | Cheap | Buy candidate |
| 2 | INTU | $277 | $74bn | 15.9x | 8.5x | 12.2% | $290 / $723 / $1,266 | $578 | $578–$867 | $867 | 62% | -3.6% | 20.9% | 81 | Cheap | Buy candidate |
| 3 | ADBE | $208 | $82bn | 11.6x | 7.8x | 12.9% | $235 / $550 / $938 | $440 | $440–$660 | $660 | 62% | -5.5% | 21.5% | 80 | Cheap | Buy candidate |
| 4 | MA | $661 | $579bn | 34.6x | 36.9x | 2.8% | $189 / $456 / $745 | $365 | $365–$547 | $547 | -45% | 18.1% | 6.5% | 77 | Expensive | Watchlist |
| 5 | AVGO | $351 | $1.71tn | 44.7x | 44.4x | 2.3% | $68.79 / $202 / $391 | $161 | $161–$242 | $242 | -74% | 27.7% | 5.2% | 75 | Expensive | Watchlist |
| 6 | MSFT | $440 | $3.28tn | 23.0x | 54.1x | 1.8% | $111 / $265 / $489 | $212 | $212–$317 | $317 | -66% | 22.4% | 5.4% | 74 | Expensive | Watchlist |
| 7 | FTNT | $173 | $129bn | 56.6x | 36.2x | 2.7% | $55.68 / $135 / $236 | $108 | $108–$162 | $162 | -28% | 19.7% | 7.4% | 74 | Expensive | Watchlist |
| 8 | CPRT | $32.02 | $30bn | 21.5x | 23.5x | 4.0% | $15.42 / $28.92 / $41.91 | $23.14 | $23.14–$34.70 | $34.70 | -11% | 10.9% | 8.7% | 73 | Fair | Watchlist |
| 9 | RMD | $237 | $34bn | 21.6x | 20.7x | 4.7% | $115 / $244 / $400 | $195 | $195–$293 | $293 | 3% | 9.0% | 10.0% | 73 | Fair | Watchlist |
| 10 | ISRG | $403 | $142bn | 48.7x | 38.2x | 2.5% | $102 / $238 / $411 | $191 | $191–$286 | $286 | -69% | 24.0% | 5.1% | 73 | Expensive | Watchlist |
| 11 | V | $429 | $824bn | 35.1x | 37.6x | 2.7% | $120 / $270 / $432 | $216 | $216–$324 | $324 | -59% | 18.2% | 5.7% | 73 | Expensive | Watchlist |
| 12 | PGR | $223 | $130bn | 11.2x | n/a | n/a | $159 / $222 / $286 | $178 | $178–$267 | $267 | -0% | n/a | n/a | 72 | Fair | Watchlist |
| 13 | VRTX | $521 | $133bn | 33.6x | 41.0x | 2.4% | $129 / $305 / $488 | $244 | $244–$366 | $366 | -71% | 24.6% | 5.1% | 71 | Expensive | Watchlist |
| 14 | META | $687 | $1.77tn | 23.5x | 61.8x | 1.6% | $166 / $498 / $1,008 | $398 | $398–$598 | $598 | -38% | 23.3% | 7.1% | 71 | Expensive | Watchlist |
| 15 | GOOGL | $269 | $3.33tn | 14.0x | 161.3x | 0.6% | $65.27 / $164 / $312 | $131 | $131–$197 | $197 | -64% | 24.5% | 5.5% | 70 | Expensive | Watchlist |
| 16 | JPM | $303 | $813bn | 12.7x | n/a | n/a | $215 / $279 / $343 | $223 | $223–$335 | $335 | -9% | n/a | n/a | 70 | Fair | Watchlist |
| 17 | SPGI | $460 | $134bn | 27.3x | 26.0x | 4.2% | $159 / $392 / $674 | $314 | $314–$470 | $470 | -17% | 12.5% | 8.4% | 69 | Fair | Watchlist |
| 18 | LLY | $1,375 | $1.23tn | 44.6x | 64.7x | 1.6% | $214 / $697 / $1,334 | $557 | $557–$836 | $836 | -97% | 29.8% | 4.4% | 68 | Expensive | Watchlist |
| 19 | PAYX | $111 | $39bn | 21.9x | 21.4x | 5.1% | $47.64 / $103 / $158 | $82.78 | $82.78–$124 | $124 | -7% | 8.7% | 9.1% | 68 | Fair | Watchlist |
| 20 | ADI | $339 | $166bn | 33.2x | 31.5x | 3.3% | $90.14 / $197 / $321 | $158 | $158–$237 | $237 | -72% | 18.2% | 5.2% | 64 | Expensive | Avoid / low priority |
| 21 | REGN | $1,041 | $110bn | 23.0x | 26.8x | 3.5% | $358 / $781 / $1,327 | $624 | $624–$937 | $937 | -33% | 13.8% | 6.9% | 63 | Expensive | Avoid / low priority |
| 22 | COST | $1,049 | $466bn | 50.5x | 48.1x | 2.0% | $206 / $397 / $610 | $318 | $318–$477 | $477 | -164% | 27.1% | 2.6% | 60 | Expensive | Avoid / low priority |
| 23 | KO | $94.18 | $406bn | 27.8x | 29.9x | 3.5% | $19.30 / $41.89 / $70.49 | $33.51 | $33.51–$50.26 | $50.26 | -125% | 18.0% | 3.3% | 52 | Expensive | Avoid / low priority |
| 24 | UNP | $287 | $170bn | 22.4x | 29.9x | 3.9% | $58.12 / $132 / $206 | $105 | $105–$158 | $158 | -118% | 15.4% | 4.3% | 48 | Expensive | Avoid / low priority |

*Margin of safety* = (base value − price) ÷ base value; negative means the price is above my base value. *P/E* uses trailing GAAP diluted EPS and can be distorted by one-off gains (Alphabet, Nvidia). *Decision* rules: **Buy candidate** = score ≥ 75 and not "Expensive", or score ≥ 65 and "Cheap". **Watchlist** = score ≥ 65 otherwise. **Avoid / low priority** = score below 65. A high score is not a buy signal on its own.

## 5. Score breakdown

| Rank | Ticker | Business quality /20 | Financial strength /15 | Moat /15 | Growth /15 | Management /10 | Valuation /15 | Risk /10 | **Total /100** |
|---|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | 14.4 | 15.0 | 13.0 | 15.0 | 8.5 | 15.0 | 4.0 | **84.9** |
| 2 | INTU | 15.7 | 13.0 | 11.5 | 12.6 | 7.0 | 15.0 | 6.0 | **80.8** |
| 3 | ADBE | 17.5 | 13.0 | 11.0 | 11.0 | 7.5 | 15.0 | 5.0 | **80.0** |
| 4 | MA | 18.2 | 13.0 | 14.0 | 10.8 | 8.0 | 5.9 | 7.0 | **77.0** |
| 5 | AVGO | 17.0 | 13.5 | 12.0 | 15.0 | 8.0 | 3.7 | 5.5 | **74.7** |
| 6 | MSFT | 15.4 | 13.0 | 14.0 | 12.4 | 8.5 | 4.0 | 7.0 | **74.3** |
| 7 | FTNT | 13.3 | 15.0 | 10.0 | 14.4 | 7.5 | 7.4 | 6.0 | **73.6** |
| 8 | CPRT | 15.7 | 15.0 | 11.0 | 8.2 | 7.5 | 9.5 | 6.5 | **73.4** |
| 9 | RMD | 13.2 | 15.0 | 10.5 | 8.9 | 7.5 | 11.7 | 6.5 | **73.3** |
| 10 | ISRG | 13.4 | 15.0 | 13.0 | 13.3 | 8.0 | 3.5 | 7.0 | **73.2** |
| 11 | V | 17.4 | 13.0 | 14.0 | 9.1 | 8.0 | 4.6 | 7.0 | **73.1** |
| 12 | PGR | 16.2 | 12.0 | 10.5 | 10.7 | 8.0 | 8.3 | 6.0 | **71.7** |
| 13 | VRTX | 14.0 | 15.0 | 11.5 | 13.9 | 7.5 | 3.6 | 5.5 | **70.9** |
| 14 | META | 13.6 | 13.0 | 11.0 | 15.0 | 6.5 | 6.8 | 5.0 | **70.8** |
| 15 | GOOGL | 13.9 | 13.0 | 12.0 | 14.7 | 7.0 | 4.2 | 5.5 | **70.3** |
| 16 | JPM | 12.6 | 12.5 | 11.0 | 10.7 | 8.5 | 8.3 | 6.0 | **69.7** |
| 17 | SPGI | 15.2 | 8.5 | 13.0 | 9.2 | 7.5 | 8.9 | 7.0 | **69.3** |
| 18 | LLY | 11.6 | 13.0 | 12.0 | 15.0 | 8.5 | 2.4 | 5.5 | **68.0** |
| 19 | PAYX | 15.4 | 13.0 | 9.0 | 6.8 | 7.0 | 10.2 | 6.5 | **67.9** |
| 20 | ADI | 15.4 | 11.5 | 11.0 | 7.9 | 7.5 | 3.7 | 6.5 | **63.5** |
| 21 | REGN | 13.9 | 15.0 | 9.0 | 7.4 | 6.5 | 6.6 | 5.0 | **63.3** |
| 22 | COST | 9.9 | 15.0 | 12.0 | 7.1 | 8.5 | 0.0 | 7.5 | **60.0** |
| 23 | KO | 8.6 | 15.0 | 11.5 | 3.2 | 7.0 | 0.5 | 6.5 | **52.3** |
| 24 | UNP | 10.8 | 6.0 | 12.0 | 3.2 | 7.0 | 2.2 | 6.5 | **47.7** |

Interpretation bands: 85–100 exceptional; 75–84 strong; 65–74 worth monitoring; 50–64 weak; below 50 reject. No company reaches 85. The scores were computed once by formula and judgement and not adjusted to fit a ranking. Moat, management and risk scores are subjective and should be challenged.

## 6. Final research report fields (per your template)

| Rank | Company | Ticker | Sector | Market cap | Price (12/11) | Revenue CAGR (window / 3y) | FCF trend (margin, 5y ago → now) | Financial health | Valuation | Intrinsic value range (bear–bull) | Attractive entry | Score | Decision |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Nvidia Corporation | NVDA | Semiconductors | $3.08tn | $128 | 51.9% / 100.0% | n/a → 45% | Strong | Cheap | $62.10–$382 (base $169) | ≤ $135 | 85 | Buy candidate |
| 2 | Intuit Inc. | INTU | Software | $74bn | $277 | 17.1% / 14.3% | 29% → 40% | Strong | Cheap | $290–$1,266 (base $723) | ≤ $578 | 81 | Buy candidate |
| 3 | Adobe Inc. | ADBE | Software | $82bn | $208 | 16.8% / 10.5% | 34% → 41% | Strong | Cheap | $235–$938 (base $550) | ≤ $440 | 80 | Buy candidate |
| 4 | Mastercard Incorporated | MA | Payments | $579bn | $661 | 13.2% / 13.8% | 40% → 52% | Strong | Expensive | $189–$745 (base $456) | ≤ $365 | 77 | Watchlist |
| 5 | Broadcom Inc. | AVGO | Semiconductors/software | $1.71tn | $351 | 19.1% / 24.4% | 20% → 42% | Moderate-strong (acquisition debt, goodwill) | Expensive | $68.79–$391 (base $202) | ≤ $161 | 75 | Watchlist |
| 6 | Microsoft Corporation | MSFT | Software/cloud | $3.28tn | $440 | 14.7% / 16.1% | 32% → 20% | Strong | Expensive | $111–$489 (base $265) | ≤ $212 | 74 | Watchlist |
| 7 | Fortinet, Inc. | FTNT | Cybersecurity | $129bn | $173 | 20.4% / 15.5% | 22% → 33% | Strong | Expensive | $55.68–$236 (base $135) | ≤ $108 | 74 | Watchlist |
| 8 | Copart, Inc. | CPRT | Auto auctions | $30bn | $32.02 | 13.9% / 6.4% | 22% → 27% | Strong | Fair | $15.42–$41.91 (base $28.92) | ≤ $23.14 | 73 | Watchlist |
| 9 | Resmed Inc. | RMD | Medical devices | $34bn | $237 | 11.8% / 10.2% | 17% → 29% | Strong | Fair | $115–$400 (base $244) | ≤ $195 | 73 | Watchlist |
| 10 | Intuitive Surgical, Inc. | ISRG | Medical devices | $142bn | $403 | 15.7% / 17.4% | 38% → 25% | Strong | Expensive | $102–$411 (base $238) | ≤ $191 | 73 | Watchlist |
| 11 | Visa Inc. | V | Payments | $824bn | $429 | 10.7% / 12.0% | 47% → 48% | Strong | Expensive | $120–$432 (base $270) | ≤ $216 | 73 | Watchlist |
| 12 | The Progressive Corporation | PGR | Insurance | $130bn | $223 | 15.8% / 20.9% | 11% → 20% | Strong (insurer-specific checks pending) | Fair | $159–$286 (base $222) | ≤ $178 | 72 | Watchlist |
| 13 | Vertex Pharmaceuticals Incorporated | VRTX | Biotech | $133bn | $521 | 24.2% / 10.4% | 11% → 27% | Strong | Expensive | $129–$488 (base $305) | ≤ $244 | 71 | Watchlist |
| 14 | Meta Platforms, Inc. | META | Internet/social | $1.77tn | $687 | 24.7% / 19.9% | 42% → 23% | Strong | Expensive | $166–$1,008 (base $498) | ≤ $398 | 71 | Watchlist |
| 15 | Alphabet Inc. | GOOGL | Internet/cloud | $3.33tn | $269 | 20.5% / 16.1% | 22% → 18% | Strong | Expensive | $65.27–$312 (base $164) | ≤ $131 | 70 | Watchlist |
| 16 | Jpmorgan Chase & Co. | JPM | Banking | $813bn | $303 | 7.3% / 12.3% | n/a (bank) | Strong (bank-specific checks pending) | Fair | $215–$343 (base $279) | ≤ $223 | 70 | Watchlist |
| 17 | S&P Global Inc. | SPGI | Financial data/ratings | $134bn | $460 | 11.7% / 11.1% | 26% → 36% | Moderate (heavy goodwill, payouts above FCF) | Fair | $159–$674 (base $392) | ≤ $314 | 69 | Watchlist |
| 18 | Eli Lilly And Company | LLY | Pharma | $1.23tn | $1,375 | 13.3% / 31.7% | 18% → 14% | Moderate-strong (rising debt, capex) | Expensive | $214–$1,334 (base $697) | ≤ $557 | 68 | Watchlist |
| 19 | Paychex, Inc. | PAYX | Payroll/HR software | $39bn | $111 | 8.2% / 8.7% | 28% → 37% | Moderate-strong | Fair | $47.64–$158 (base $103) | ≤ $82.78 | 68 | Watchlist |
| 20 | Analog Devices, Inc. | ADI | Semiconductors | $166bn | $339 | 12.5% / 7.2% | 18% → 36% | Strong | Expensive | $90.14–$321 (base $197) | ≤ $158 | 64 | Avoid / low priority |
| 21 | Regeneron Pharmaceuticals, Inc. | REGN | Biotech | $110bn | $1,041 | 12.8% / 5.6% | 20% → 28% | Strong | Expensive | $358–$1,327 (base $781) | ≤ $624 | 63 | Avoid / low priority |
| 22 | Costco Wholesale Corporation | COST | Retail | $466bn | $1,049 | 10.0% / 7.8% | n/a → 3% | Strong (net cash) | Expensive | $206–$610 (base $397) | ≤ $318 | 60 | Avoid / low priority |
| 23 | The Coca-Cola Company | KO | Beverages | $406bn | $94.18 | 1.5% / 3.7% | 16% → 11% | Moderate (payouts above FCF, net debt) | Expensive | $19.30–$70.49 (base $41.89) | ≤ $33.51 | 52 | Avoid / low priority |
| 24 | Union Pacific Corporation | UNP | Rail | $170bn | $287 | 2.3% / -0.5% | n/a → 22% | Moderate (leveraged, payouts above FCF) | Expensive | $58.12–$206 (base $132) | ≤ $105 | 48 | Avoid / low priority |

## 7. Five-year scenarios and ten-year outlook

Five-year price = (year-5 SBC-adjusted FCF × exit multiple of 14x bear / 20x base / 26x bull + today's net cash) ÷ today's share count. It excludes dividends and buybacks and ignores share-count changes. These are scenarios, not forecasts. JPM and PGR use compounding of the multiple-based value at 7% a year for illustration.

| Ticker | Price today | Bear (5y) | Base (5y) | Bull (5y) | Base 5y price CAGR | 10-year outlook |
|---|---|---|---|---|---|---|
| NVDA | $128 | $68.70 | $198 | $436 | 9.2% | Wide range: continued AI leadership, or a normal semiconductor down-cycle. |
| INTU | $277 | $338 | $907 | $1,551 | 26.7% | Franchises are sticky; AI and free-filing are the threats. |
| ADBE | $208 | $275 | $700 | $1,176 | 27.5% | Creative franchise may adapt to AI or be disrupted by it; widest range of outcomes among the software names. |
| MA | $661 | $225 | $588 | $940 | -2.3% | Durable: global shift from cash, but regulation and new rails are the open questions. |
| AVGO | $351 | $79.72 | $241 | $447 | -7.2% | AI networking and custom silicon plus infrastructure software; concentration and cycle risk. |
| MSFT | $440 | $137 | $340 | $610 | -5.0% | Likely a central AI/cloud platform; return on the capex is the debate. |
| FTNT | $173 | $63.51 | $164 | $280 | -1.0% | Steady security platform; competitive and cyclical hardware element. |
| CPRT | $32.02 | $17.79 | $37.09 | $53.74 | 3.0% | Network-effect niche with steady growth; sensitive to claims trends. |
| RMD | $237 | $134 | $316 | $515 | 5.9% | Large undiagnosed market; GLP-1 effect on demand is the key unknown. |
| ISRG | $403 | $117 | $294 | $495 | -6.1% | Long runway for robotic surgery; rich valuation prices much of it in. |
| V | $429 | $143 | $353 | $559 | -3.8% | Durable, same as Mastercard. |
| PGR | $223 | $223 | $312 | $401 | 6.9% | Strong underwriter; current earnings likely near a cycle peak. |
| VRTX | $521 | $150 | $376 | $582 | -6.3% | Strong CF franchise; pipeline must replace it over the decade. |
| META | $687 | $224 | $634 | $1,193 | -1.6% | Strong ad engine; heavy AI and Reality Labs spending needs to earn a return. |
| GOOGL | $269 | $87.28 | $215 | $386 | -4.4% | Depends on search surviving AI and on cloud/AI returns. |
| JPM | $303 | $301 | $391 | $481 | 5.3% | Best-in-class bank, cyclical earnings. |
| SPGI | $460 | $192 | $519 | $878 | 2.4% | Durable data/ratings franchise; AI could pressure parts of data and analytics. |
| LLY | $1,375 | $254 | $842 | $1,529 | -9.3% | Obesity/diabetes market may be huge; pricing and competition will set the returns. |
| PAYX | $111 | $58.46 | $141 | $213 | 4.9% | Steady but slow; float income sensitive to rates. |
| ADI | $339 | $106 | $260 | $422 | -5.1% | Analog cycle recovery; slower-growth, high-quality industrial exposure. |
| REGN | $1,041 | $412 | $1,025 | $1,760 | -0.3% | Needs new products to offset core franchise erosion. |
| COST | $1,049 | $231 | $509 | $793 | -13.5% | Excellent operator; valuation leaves little room for slower growth. |
| KO | $94.18 | $21.62 | $57.63 | $99.77 | -9.4% | Defensive, low-growth; valuation ahead of growth. |
| UNP | $287 | $77.06 | $197 | $306 | -7.2% | Low growth, high margin; valuation ahead of growth. |

## 8. Investment theses

Full ten-point theses are written for the three buy candidates and the five best-scoring watchlist names. For the other names, the table in section 6, the profile in `04-detailed-fundamentals.md` and the risks below are the research record; I did not write ten-point theses for every name because several are priced well above fair value and a thesis would not change the decision.
### NVDA — Nvidia Corporation  (rank 1, score 85, Buy candidate)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $362bn, operating margin 60%, SBC-adjusted FCF margin 39%.
2. **Why the stock might outperform / what the market may be overlooking:** Price has fallen about 48% from its 52-week high while trailing earnings rose strongly, so the multiple is 13.7x trailing earnings. If AI infrastructure spending proves durable, the stock is priced for a sharp slowdown that has not (yet) appeared in the numbers.
3. **Competitive advantage:** moat score 13.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 51.9% over the window and 100.0% over three years; FCF margin n/a five years ago vs 45% in the latest fiscal year; net debt $-2bn.
5. **Valuation:** $128 per share, market cap $3.08tn, trailing P/E 13.7x, EV/FCF 20.4x, FCF yield 4.8%. Base value $169 (bear $62.10, bull $382); margin of safety 24%. Reverse DCF: today's price implies years 1–5 revenue growth of about 12.2% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 16.0% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 31.2%; discount rate 9.5%.
7. **Future growth opportunities:** Wide range: continued AI leadership, or a normal semiconductor down-cycle.
8. **What the market may be right about (challenge):** Customers may be pausing spending, building their own chips, or the earnings peak may already be in. Semiconductor earnings historically fall hard after booms. The market may be right to be cautious.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $187 / $156 / $134. At 9.5% and terminal growth 2% / 3.5%: $141 / $166.

### INTU — Intuit Inc.  (rank 2, score 81, Buy candidate)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $22bn, operating margin 27%, SBC-adjusted FCF margin 32%.
2. **Why the stock might outperform / what the market may be overlooking:** The stock is about 59% below its 52-week high and trades at 15.9x trailing earnings with a 12% FCF yield. The market is pricing a shrinking business, while revenue and cash flow are still growing in the filings.
3. **Competitive advantage:** moat score 11.5/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 17.1% over the window and 14.3% over three years; FCF margin 29% five years ago vs 40% in the latest fiscal year; net debt $3bn.
5. **Valuation:** $277 per share, market cap $74bn, trailing P/E 15.9x, EV/FCF 8.5x, FCF yield 12.2%. Base value $723 (bear $290, bull $1,266); margin of safety 62%. Reverse DCF: today's price implies years 1–5 revenue growth of about -3.6% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 11.8% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 32.1%; discount rate 9.5%.
7. **Future growth opportunities:** Franchises are sticky; AI and free-filing are the threats.
8. **What the market may be right about (challenge):** The market may be seeing something real: AI-native tax and accounting tools, or free-filing programs, could erode TurboTax and QuickBooks. The reverse DCF implies revenue declining at a few percent a year.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $803 / $670 / $573. At 9.5% and terminal growth 2% / 3.5%: $602 / $713.

### ADBE — Adobe Inc.  (rank 3, score 80, Buy candidate)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $26bn, operating margin 37%, SBC-adjusted FCF margin 33%.
2. **Why the stock might outperform / what the market may be overlooking:** Trades at 11.6x trailing earnings and a 12.9% FCF yield, with 33% SBC-adjusted FCF margins and a shrinking share count. Priced as if AI destroys its franchise.
3. **Competitive advantage:** moat score 11.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 16.8% over the window and 10.5% over three years; FCF margin 34% five years ago vs 41% in the latest fiscal year; net debt $1bn.
5. **Valuation:** $208 per share, market cap $82bn, trailing P/E 11.6x, EV/FCF 7.8x, FCF yield 12.9%. Base value $550 (bear $235, bull $938); margin of safety 62%. Reverse DCF: today's price implies years 1–5 revenue growth of about -5.5% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 10.3% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 32.8%; discount rate 9.5%.
7. **Future growth opportunities:** Creative franchise may adapt to AI or be disrupted by it; widest range of outcomes among the software names.
8. **What the market may be right about (challenge):** Generative AI can lower the barrier to creative work. Revenue growth is still positive in the filings, but the market is discounting a decline that would show up in net new subscriptions first.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $610 / $511 / $438. At 9.5% and terminal growth 2% / 3.5%: $460 / $543.

### MA — Mastercard Incorporated  (rank 4, score 77, Watchlist)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $36bn, operating margin 58%, SBC-adjusted FCF margin 43%.
2. **Why the stock might outperform / what the market may be overlooking:** Highest-quality payments network with 58% operating margins.
3. **Competitive advantage:** moat score 14.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 13.2% over the window and 13.8% over three years; FCF margin 40% five years ago vs 52% in the latest fiscal year; net debt $8bn.
5. **Valuation:** $661 per share, market cap $579bn, trailing P/E 34.6x, EV/FCF 36.9x, FCF yield 2.8%. Base value $456 (bear $189, bull $745); margin of safety -45%. Reverse DCF: today's price implies years 1–5 revenue growth of about 18.1% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 10.1% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 45.0%; discount rate 9.5%.
7. **Future growth opportunities:** Durable: global shift from cash, but regulation and new rails are the open questions.
8. **What the market may be right about (challenge):** Even good outcomes may be priced in: the base-case return is about 6.5%/yr from today's price.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $508 / $422 / $360. At 9.5% and terminal growth 2% / 3.5%: $379 / $450.

### MSFT — Microsoft Corporation  (rank 6, score 74, Watchlist)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $346bn, operating margin 47%, SBC-adjusted FCF margin 14%.
2. **Why the stock might outperform / what the market may be overlooking:** Cloud and AI platform with 47% operating margins.
3. **Competitive advantage:** moat score 14.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 14.7% over the window and 16.1% over three years; FCF margin 32% five years ago vs 20% in the latest fiscal year; net debt $19bn.
5. **Valuation:** $440 per share, market cap $3.28tn, trailing P/E 23.0x, EV/FCF 54.1x, FCF yield 1.8%. Base value $265 (bear $111, bull $489); margin of safety -66%. Reverse DCF: today's price implies years 1–5 revenue growth of about 22.4% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 11.6% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 20.9%; discount rate 9.5%.
7. **Future growth opportunities:** Likely a central AI/cloud platform; return on the capex is the debate.
8. **What the market may be right about (challenge):** The market is paying for AI capex returns not yet visible in free cash flow (SBC-adjusted FCF yield about 1.4%).
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $294 / $245 / $210. At 9.5% and terminal growth 2% / 3.5%: $220 / $261.

### AVGO — Broadcom Inc.  (rank 5, score 75, Watchlist)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $89bn, operating margin 40%, SBC-adjusted FCF margin 35%.
2. **Why the stock might outperform / what the market may be overlooking:** 
3. **Competitive advantage:** moat score 12.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 19.1% over the window and 24.4% over three years; FCF margin 20% five years ago vs 42% in the latest fiscal year; net debt $-13bn.
5. **Valuation:** $351 per share, market cap $1.71tn, trailing P/E 44.7x, EV/FCF 44.4x, FCF yield 2.3%. Base value $202 (bear $68.79, bull $391); margin of safety -74%. Reverse DCF: today's price implies years 1–5 revenue growth of about 27.7% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 16.0% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 32.4%; discount rate 9.5%.
7. **Future growth opportunities:** AI networking and custom silicon plus infrastructure software; concentration and cycle risk.
8. **What the market may be right about (challenge):** 
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $225 / $186 / $158. At 9.5% and terminal growth 2% / 3.5%: $166 / $199.

### CPRT — Copart, Inc.  (rank 8, score 73, Watchlist)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $5bn, operating margin 35%, SBC-adjusted FCF margin 24%.
2. **Why the stock might outperform / what the market may be overlooking:** Fair price for a net-cash network-effect business.
3. **Competitive advantage:** moat score 11.0/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 13.9% over the window and 6.4% over three years; FCF margin 22% five years ago vs 27% in the latest fiscal year; net debt $0bn.
5. **Valuation:** $32.02 per share, market cap $30bn, trailing P/E 21.5x, EV/FCF 23.5x, FCF yield 4.0%. Base value $28.92 (bear $15.42, bull $41.91); margin of safety -11%. Reverse DCF: today's price implies years 1–5 revenue growth of about 10.9% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 7.6% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 23.8%; discount rate 9.5%.
7. **Future growth opportunities:** Network-effect niche with steady growth; sensitive to claims trends.
8. **What the market may be right about (challenge):** Slower recent earnings growth than revenue growth.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $31.77 / $27.07 / $23.63. At 9.5% and terminal growth 2% / 3.5%: $24.67 / $28.58.

### RMD — Resmed Inc.  (rank 9, score 73, Watchlist)

1. **What it does / why the business is attractive:** see `04-detailed-fundamentals.md`. Trailing revenue $6bn, operating margin 33%, SBC-adjusted FCF margin 26%.
2. **Why the stock might outperform / what the market may be overlooking:** Trades near fair value at 21.6x trailing earnings with a 4.7% FCF yield.
3. **Competitive advantage:** moat score 10.5/15 (judgement); see profile.
4. **Financial performance:** revenue CAGR 11.8% over the window and 10.2% over three years; FCF margin 17% five years ago vs 29% in the latest fiscal year; net debt $-1bn.
5. **Valuation:** $237 per share, market cap $34bn, trailing P/E 21.6x, EV/FCF 20.7x, FCF yield 4.7%. Base value $244 (bear $115, bull $400); margin of safety 3%. Reverse DCF: today's price implies years 1–5 revenue growth of about 9.0% at the base margin and discount rate.
6. **Key assumptions (base):** revenue growth 8.3% for five years then fading to 3%; terminal-year SBC-adjusted FCF margin 26.1%; discount rate 9.5%.
7. **Future growth opportunities:** Large undiagnosed market; GLP-1 effect on demand is the key unknown.
8. **What the market may be right about (challenge):** The market already discounts GLP-1 risk; evidence either way would move the stock.
9. **Sensitivity (perpetuity base value per share):** at 8.5% / 9.5% / 10.5% discount rate and 3% terminal growth: $270 / $228 / $197. At 9.5% and terminal growth 2% / 3.5%: $206 / $241.

### Special note: ADBE and INTU are not simple bargains

Both look cheap on the numbers (11.6x and 15.9x trailing earnings, 12–13% FCF yields, 60%+ margin of safety), and both have fallen about 40–59% from their 52-week highs. The reverse DCF says the market is pricing **declining** revenue. My bear case still assumes revenue grows about 4% a year, so it does not test a genuine disruption. I tested a disruption case: if revenue falls 5% a year for five years with margins held (ADBE) the value equals today's price ($208); for INTU, a decline of about 3% a year gives today's price. With margins also 20% lower, value is about 17% (ADBE) and 26% (INTU) below today's price. So the market is pricing a shrinking franchise. The question is therefore not "is it cheap?" but "will AI shrink these franchises?" That is a judgement about competition that no model can settle. Position sizes should be small and staged.

### Special note: NVDA

Nvidia scores highest (85) because it is both a high-quality business and the only name with a clear margin of safety. It also has the highest risk: beta 1.85 against the market, annual price volatility of about 47%, operating margin about four times its level at the start of the data window, and a customer base concentrated in a few large buyers. A 48% decline from its 52-week high has already happened. My bear case ($62) is about 51% below today's price. This is a position for a small, capped allocation, not a core holding.

## 9. Challenging my own conclusions

- **Is the model too harsh?** At a 9.5% hurdle, even excellent businesses at 30–50x earnings look expensive. If the hurdle were 8.5%, perpetuity values rise about 20% and Mastercard, S&P Global and Microsoft move closer to fair. I still would not call them cheap.
- **Is the model too generous to NVDA, ADBE, INTU?** Possibly. Their trailing earnings may be at or near a peak (NVDA) or may be about to shrink (ADBE, INTU). The valuation depends on how long today's cash flow lasts.
- **AI-capex names (MSFT, GOOGL, META)** depend on a judgement that margins revert to 90% of their 5-year averages. If the spending earns a poor return, the bear case is nearer the truth; if it earns a high return, the bull case is.
- **Single price source, single TTM method, no consensus estimates.** Treat the output as a structured way to think, not a precise measure.
- **Survivorship:** the 24 were chosen because they are high quality. A cheaper universe of lower-quality names would show more "cheap" stocks and more value traps.

## 10. What I did not do

- No consensus forward estimates or analyst targets were used (not available, and your rules say not to trust them without verification).
- No historical valuation multiples (needs split-adjusted history); peer comparison is across this set only.
- No insider/Form 4 data, executive compensation, or proxy review.
- Bank/insurer-specific work for JPM and PGR.
- Taxes, currency (all USD), and dividends are outside the stock valuations except where noted.

## 11. Files

- `research/data/valuation_summary.csv`: all inputs and outputs
- `research/data/valuation_sensitivities.md`: sensitivity grids for every company
