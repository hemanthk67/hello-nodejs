# Phase 7: Detailed Fundamental Analysis (24 companies)

**Research date:** 2026-12-12  |  **Data:** SEC EDGAR XBRL 10-K annual data, up to 10 fiscal years per company (data in `research/data/fundamentals/`)
**Status:** Financial-statement analysis is complete for the items I could measure. **No valuation** has been applied. Moat and management comments are my judgement and are flagged as such. Items not yet verified are listed in section 4.
**Not personalised financial advice.**

## 1. Which 24, and why

From the 40 Stage 3 names I took 24 into detailed analysis. **Not carried forward**, with reasons:
- **ANET, PLTR, MU, BKNG, FICO, CRM, KLAC, LRCX, DXCM, MSCI, SCHW, BX, EOG, MNST, DECK, IDXX:** not rejected on quality. They either carry peak-margin or unproven-durability flags (ANET, PLTR, MU, BKNG), leverage (FICO, MSCI), a second semiconductor-equipment name with the same cycle as other chip names (KLAC, LRCX), or overlap with stronger names in the same industry (CRM vs MSFT/ADBE/INTU, SCHW/BX vs financials already included). They stay on the research list and can be brought in if valuation makes the case.
- **Added from the overlay:** COST, KO, UNP, PGR, JPM, REGN, LLY, SPGI, GOOGL, META, as set out in the screening report.

## 2. Phase 7 summary table

| Ticker | Decision | Rev CAGR (window) | Rev CAGR 3y | NI CAGR 3y | Op margin | FCF margin | FCF/NI (5y) | SBC % rev | Net debt $bn | Return % of FCF (5y) | Goodwill+intang. % assets |
|---|---|---|---|---|---|---|---|---|---|---|---|
| MA | Advance | 13.2% | 13.8% | 14.7% | 58% | 52% | 108% | 1.8% | 8.4 | 91% | 28% |
| V | Advance | 10.7% | 12.0% | 10.8% | 61% | 48% | 106% | 2.0% | 9.1 | 100% | 51% |
| SPGI | Advance | 11.7% | 11.1% | 11.2% | 42% | 36% | 120% | 1.5% | 11.3 | 139% | 86% |
| MSFT | Advance | 14.7% | 16.1% | 22.7% | 47% | 20% | 75% | 3.7% | 19.4 | 66% | 16% |
| GOOGL | Advance | 20.5% | 16.1% | 20.2% | 32% | 18% | 83% | 6.2% | 17.8 | 82% | 6% |
| META | Advance | 24.7% | 19.9% | 37.6% | 41% | 23% | 92% | 10.2% | 22.9 | 79% | 8% |
| ADBE | Advance | 16.8% | 10.5% | 14.5% | 37% | 41% | 141% | 8.2% | 0.8 | 92% | 44% |
| INTU | Advance | 17.1% | 14.3% | 24.2% | 27% | 40% | 178% | 9.6% | 3.0 | 69% | 38% |
| FTNT | Advance | 20.4% | 15.5% | 29.3% | 31% | 33% | 149% | 4.1% | -1.5 | 77% | 3% |
| AVGO | Advance, flagged | 19.1% | 24.4% | 26.2% | 40% | 42% | 182% | 11.8% | -13.0 | 68% | 76% |
| ADI | Advance, flagged | 12.5% | 7.2% | 14.7% | 39% | 36% | 147% | 2.4% | 6.2 | 102% | 68% |
| NVDA | Advance, flagged | 51.9% | 100.0% | 201.8% | 60% | 45% | 85% | 3.0% | -2.1 | 49% | 12% |
| ISRG | Advance | 15.7% | 17.4% | 29.3% | 29% | 25% | 72% | 7.8% | -3.4 | 73% | 2% |
| VRTX | Advance | 24.2% | 10.4% | 6.0% | 35% | 27% | 98% | 5.7% | -5.1 | 42% | 6% |
| RMD | Advance | 11.8% | 10.2% | 19.3% | 33% | 29% | 89% | 1.8% | -1.1 | 48% | 32% |
| LLY | Advance | 13.3% | 31.7% | 49.0% | n/a | 14% | 59% | 1.0% | 35.2 | 122% | 11% |
| COST | Advance | 10.0% | 7.8% | 13.6% | 4% | 3% | 91% | 0.3% | -14.0 | 59% | 1% |
| CPRT | Advance | 13.9% | 6.4% | 6.2% | 35% | 27% | 76% | 0.8% | 0.0 | 32% | 6% |
| JPM | Advance, conditional | 7.3% | 12.3% | 14.8% | n/a | n/a | n/a | 2.0% | 0.0 | n/a | 1% |
| PGR | Advance, conditional | 15.8% | 20.9% | 150.2% | n/a | 20% | 345% | 0.2% | 0.0 | 14% | 0% |
| REGN | Watchlist | 12.8% | 5.6% | 1.3% | 25% | 28% | 91% | 6.9% | -1.1 | 55% | 3% |
| UNP | Watchlist | 2.3% | -0.5% | 0.7% | 40% | 22% | 83% | 0.6% | 30.5 | 122% | 0% |
| KO | Watchlist | 1.5% | 3.7% | 11.2% | 29% | 11% | 78% | 0.6% | -10.3 | 114% | 15% |
| PAYX | Watchlist | 8.2% | 8.7% | 4.2% | 40% | 37% | 109% | 1.5% | 3.5 | 86% | 38% |

**Decisions:** *Advance* = goes to valuation (Phases 8–9). *Flagged* = advances with a specific caution. *Conditional* = JPM and PGR need bank/insurer-specific work (return on tangible equity, capital ratios, credit quality; combined ratio, reserves) that I have not yet done; FCF is not meaningful for them. *Watchlist* = quality is real but growth, returns or payout sustainability is too weak to justify capital without a cheaper price.

## 3. Cross-company findings

1. **Cash conversion is excellent where it matters.** Most advancing names turn more than 80% of net income into FCF, and many exceed 100% (Adobe 141%, Intuit 178%, Fortinet 149%, Broadcom 182%, ADI 147%). High conversion supports earnings quality. Check that the numbers in the table above are reproduced from the 10-K cash flow statements before relying on them.
2. **Stock-based compensation is a real cost.** Broadcom (11.8% of revenue), Meta (10.2%), Intuit (9.6%) and Adobe (8.2%) pay heavily in stock. Meta, Adobe and Intuit have still reduced share counts over three years; Broadcom's share count rose about 15%, mainly from the VMware acquisition.
3. **Goodwill is a hidden risk in several.** Goodwill and intangibles are 86% of S&P Global's assets, about 68% of Broadcom's and ADI's, and 44% of Adobe's. Impairments are rare for dominant franchises but would show up as a one-time hit to earnings and book value.
4. **The AI capex cycle has lowered FCF margins at the platforms.** Microsoft's FCF margin is 20% against 32% at the start of its window, Meta's 23% against 42%, Alphabet's 18% against 22%. Revenue growth has been strong, so this is investment, not decline, but the payoff is unproven.
5. **Payout above 100% of FCF is a flag, not a virtue.** S&P Global (139%), Union Pacific (122%) and Coca-Cola (114%) have returned more than their FCF over five years, which requires debt or cash drawdown. Mastercard, Visa and Adobe return 90–100% of FCF with very low net debt, which is sustainable.
6. **Growth is not uniform.** Over the last three years, Union Pacific revenue fell (-0.5% CAGR), Regeneron net income grew about 1%, and Paychex about 4%. Nvidia's three-year growth (100% revenue, 200% net income) is exceptional and is unlikely to repeat; I would not extrapolate it.
7. **Quality leaders:** Visa, Mastercard, S&P Global, Microsoft, Intuit, Adobe, Fortinet and Intuitive Surgical combine 10%+ revenue growth, high margins, strong cash conversion and low or manageable net debt.

## 4. Pending verification (not yet done)

- **Insider ownership, insider transactions and executive compensation:** not retrieved (Forms 4 and proxy statements).
- **Corporate governance:** dual-class and founder-control structures (e.g., Meta, Alphabet) are general knowledge, not checked against current filings.
- **10-K text:** business descriptions, risk factors, segment and customer concentration were not read. Moat comments are my judgement.
- **Bank/insurer metrics** for JPM and PGR.
- **Auditor opinions and restatements, off-balance-sheet items, revenue-recognition notes:** not checked. I did compute goodwill share and the cash-to-earnings ratio only.
- **Cross-check against 10-K figures:** my calculations come straight from XBRL tags. Capex and debt tags vary by filer; where a number looks odd, confirm in the filing. Share and EPS series across stock splits are unreliable, so only three-year figures (restated in the latest filings) are shown.
- **Quarterly updates:** latest fiscal years end Nov 2025 – Oct 2026; recent quarters were not included.

## 5. Method notes

- FCF = operating cash flow minus capex (PP&E and productive assets). Capex tags vary; the NVDA FCF for years before FY2022 are n/a for missing capex data.
- ROIC (my estimate) = operating income × (1 − tax rate, bounded 10–30%) ÷ (debt + equity − cash). It is not meaningful where buybacks have shrunk equity (Mastercard, Visa, Costco) and where inputs are missing.
- ROE and debt/equity are distorted for the same reason.
- Returns on cumulative FCF use the last five fiscal years.

## 6. Company profiles

### MA — Mastercard Incorporated  |  Phase 7 decision: **Advance**

*Two-sided payments network (issuers and merchants); scale and acceptance are very hard to replicate.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $32.8bn, CAGR 13.2% (last 3 yrs 13.8%); net income CAGR last 3 yrs 14.7%; 3-yr diluted EPS CAGR 17.4%.
- **Profitability:** operating margin 58% (10-yr range 49% to 58%); net margin 46%; gross margin n/a.
- **Cash:** FCF $17.2bn (52% of revenue vs 40% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 108%; SBC 1.8% of revenue.
- **Balance sheet:** debt $19.0bn, cash $10.6bn, net debt $8.4bn; debt/equity 2.46x; interest cover 26x; current ratio 1.03x; goodwill+intangibles 28% of assets; ROE 193%; ROIC (my estimate) 94%.
- **Capital return (5 yrs):** buybacks $46.4bn, dividends $11.0bn = 91% of cumulative FCF; acquisitions $7.3bn (12% of FCF); 3-yr diluted share change -6.7%.
- **Management and capital allocation (data plus judgement):** Consistent buybacks and dividends; very low SBC. Equity is small because of buybacks, so ROE/ROIC look extreme and are not comparable.
- **Main risks:** Interchange regulation and litigation; account-to-account, stablecoin and real-time payment rails; cross-border travel cycles.
- **Thesis invalidators:** Evidence that merchant/issuer fees must fall materially, or a rival rail gains meaningful share of card volume.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 10.8 | 53% | 4.1 | 4.3 | 40% | 0.5% |
| 2017-12-31 | 12.5 | 53% | 3.9 | 5.4 | 43% | 1.4% |
| 2018-12-31 | 14.9 | 49% | 5.9 | 5.9 | 39% | 1.3% |
| 2019-12-31 | 16.9 | 57% | 8.1 | 7.8 | 46% | 1.5% |
| 2020-12-31 | 15.3 | 53% | 6.4 | 6.9 | 45% | 1.7% |
| 2021-12-31 | 18.9 | 53% | 8.7 | 9.1 | 48% | 1.4% |
| 2022-12-31 | 22.2 | 55% | 9.9 | 10.8 | 48% | 1.3% |
| 2023-12-31 | 25.1 | 56% | 11.2 | 11.6 | 46% | 1.8% |
| 2024-12-31 | 28.2 | 55% | 12.9 | 14.3 | 51% | 1.9% |
| 2025-12-31 | 32.8 | 58% | 15.0 | 17.2 | 52% | 1.8% |

### V — Visa Inc.  |  Phase 7 decision: **Advance**

*Same network economics as Mastercard, with the largest global card volume.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $45.9bn, CAGR 10.7% (last 3 yrs 12.0%); net income CAGR last 3 yrs 10.8%; 3-yr diluted EPS CAGR n/a.
- **Profitability:** operating margin 61% (10-yr range 60% to 66%); net margin 51%; gross margin n/a.
- **Cash:** FCF $22.1bn (48% of revenue vs 47% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 106%; SBC 2.0% of revenue.
- **Balance sheet:** debt $22.1bn, cash $12.9bn, net debt $9.1bn; debt/equity n/a; interest cover 37x; current ratio 0.97x; goodwill+intangibles 51% of assets; ROE n/a; ROIC (my estimate) 258%.
- **Capital return (5 yrs):** buybacks $79.2bn, dividends $20.9bn = 100% of cumulative FCF; acquisitions $4.5bn (4% of FCF); 3-yr diluted share change n/a.
- **Management and capital allocation (data plus judgement):** Heavy buyback and dividend returns; low SBC. Share data not reported under the tag I used (share-count check pending).
- **Main risks:** Same regulatory and disruption risks as Mastercard; litigation overhang.
- **Thesis invalidators:** Same as Mastercard.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-09-30 | 18.4 | 66% | 6.7 | 8.6 | 47% | 1.3% |
| 2018-09-30 | 20.6 | 63% | 10.3 | 12.2 | 59% | 1.6% |
| 2019-09-30 | 23.0 | 65% | 12.1 | 12.0 | 52% | 1.8% |
| 2020-09-30 | 21.8 | 64% | 10.9 | 9.7 | 44% | 1.9% |
| 2021-09-30 | 24.1 | 66% | 12.3 | 14.5 | 60% | 2.2% |
| 2022-09-30 | 29.3 | 64% | 15.0 | 17.9 | 61% | 2.1% |
| 2023-09-30 | 32.7 | 64% | 17.3 | 19.7 | 60% | 2.3% |
| 2024-09-30 | 35.9 | 66% | 19.7 | 18.7 | 52% | 2.4% |
| 2025-09-30 | 40.0 | 60% | 20.1 | 21.6 | 54% | 2.2% |
| 2026-09-30 | 45.9 | 61% | 23.5 | 22.1 | 48% | 2.0% |

### SPGI — S&P Global Inc.  |  Phase 7 decision: **Advance**

*Credit ratings, benchmark indices and market data: regulatory entrenchment, embedded workflows, pricing power.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $15.3bn, CAGR 11.7% (last 3 yrs 11.1%); net income CAGR last 3 yrs 11.2%; 3-yr diluted EPS CAGR 12.9%.
- **Profitability:** operating margin 42% (10-yr range 32% to 59%); net margin 29%; gross margin n/a.
- **Cash:** FCF $5.5bn (36% of revenue vs 26% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 120%; SBC 1.5% of revenue.
- **Balance sheet:** debt $13.1bn, cash $1.7bn, net debt $11.3bn; debt/equity 0.42x; interest cover 23x; current ratio 0.82x; goodwill+intangibles 86% of assets; ROE 14%; ROIC (my estimate) 12%.
- **Capital return (5 yrs):** buybacks $23.6bn, dividends $5.2bn = 139% of cumulative FCF; acquisitions $2.5bn (12% of FCF); 3-yr diluted share change -4.2%.
- **Management and capital allocation (data plus judgement):** Merged with IHS Markit (goodwill and intangibles are most of total assets); buybacks and dividends have exceeded FCF over five years. Impairment risk comes with the goodwill.
- **Main risks:** Ratings volume is cyclical with debt issuance; regulation; AI-driven competition in data and analytics; integration risk.
- **Thesis invalidators:** Ratings/indices lose pricing power, or organic growth stays well below the historic range.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 5.7 | 59% | 2.1 | 1.4 | 26% | 1.3% |
| 2017-12-31 | 6.1 | 43% | 1.5 | 1.9 | 31% | 1.6% |
| 2018-12-31 | 6.3 | 45% | 2.0 | 2.0 | 31% | 1.5% |
| 2019-12-31 | 6.7 | 48% | 2.1 | 2.7 | 40% | 1.2% |
| 2020-12-31 | 7.4 | 49% | 2.3 | 3.5 | 47% | 1.2% |
| 2021-12-31 | 8.3 | 51% | 3.0 | 3.6 | 43% | 1.5% |
| 2022-12-31 | 11.2 | 44% | 3.2 | 2.5 | 22% | 1.9% |
| 2023-12-31 | 12.5 | 32% | 2.6 | 3.6 | 29% | 1.4% |
| 2024-12-31 | 14.2 | 39% | 3.9 | 5.6 | 39% | 1.7% |
| 2025-12-31 | 15.3 | 42% | 4.5 | 5.5 | 36% | 1.5% |

### MSFT — Microsoft Corp  |  Phase 7 decision: **Advance**

*Enterprise software suite with very high switching costs, Azure scale and distribution; gaining AI position.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $331.8bn, CAGR 14.7% (last 3 yrs 16.1%); net income CAGR last 3 yrs 22.7%; 3-yr diluted EPS CAGR 22.9%.
- **Profitability:** operating margin 47% (10-yr range 30% to 47%); net margin 40%; gross margin 68%.
- **Cash:** FCF $67.0bn (20% of revenue vs 32% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 75%; SBC 3.7% of revenue.
- **Balance sheet:** debt $40.3bn, cash $20.9bn, net debt $19.4bn; debt/equity 0.09x; interest cover 51x; current ratio 1.23x; goodwill+intangibles 16% of assets; ROE 30%; ROIC (my estimate) 27%.
- **Capital return (5 yrs):** buybacks $112.9bn, dividends $110.2bn = 66% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change -0.3%.
- **Management and capital allocation (data plus judgement):** Large buybacks plus dividends; SBC is modest relative to revenue. Capital allocation is now dominated by AI capex, which has lowered FCF margin.
- **Main risks:** AI-capex return risk; regulatory and antitrust scrutiny; Copilot monetisation uncertain; concentration in a few product lines.
- **Thesis invalidators:** Cloud growth stalls while capex keeps rising, or AI products fail to earn a return.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-06-30 | 96.6 | 30% | 25.5 | 31.4 | 32% | 3.4% |
| 2018-06-30 | 110.4 | 32% | 16.6 | 32.3 | 29% | 3.6% |
| 2019-06-30 | 125.8 | 34% | 39.2 | 38.3 | 30% | 3.7% |
| 2020-06-30 | 143.0 | 37% | 44.3 | 45.2 | 32% | 3.7% |
| 2021-06-30 | 168.1 | 42% | 61.3 | 56.1 | 33% | 3.6% |
| 2022-06-30 | 198.3 | 42% | 72.7 | 65.1 | 33% | 3.8% |
| 2023-06-30 | 211.9 | 42% | 72.4 | 59.5 | 28% | 4.5% |
| 2024-06-30 | 245.1 | 45% | 88.1 | 74.1 | 30% | 4.4% |
| 2025-06-30 | 281.7 | 46% | 101.8 | 71.6 | 25% | 4.3% |
| 2026-06-30 | 331.8 | 47% | 133.7 | 67.0 | 20% | 3.7% |

### GOOGL — Alphabet Inc.  |  Phase 7 decision: **Advance**

*Search, YouTube, Android and cloud; data and distribution advantages.*

- **Growth (fiscal years 2015–2025, 9 yrs):** revenue $402.8bn, CAGR 20.5% (last 3 yrs 16.1%); net income CAGR last 3 yrs 20.2%; 3-yr diluted EPS CAGR 24.4%.
- **Profitability:** operating margin 32% (10-yr range 20% to 32%); net margin 33%; gross margin n/a.
- **Cash:** FCF $73.3bn (18% of revenue vs 22% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 83%; SBC 6.2% of revenue.
- **Balance sheet:** debt $48.5bn, cash $30.7bn, net debt $17.8bn; debt/equity 0.12x; interest cover 175x; current ratio 2.01x; goodwill+intangibles 6% of assets; ROE 32%; ROIC (my estimate) 25%.
- **Capital return (5 yrs):** buybacks $250.9bn, dividends $17.4bn = 82% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change n/a.
- **Management and capital allocation (data plus judgement):** Buybacks and a dividend; SBC is moderate. Capex rising sharply; FCF margin lower than five years earlier.
- **Main risks:** Search disruption by AI assistants; antitrust remedies; ad cyclicality; capex intensity.
- **Thesis invalidators:** Search share or monetisation falls structurally, or antitrust remedies break distribution deals.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2015-12-31 | 75.0 | 26% | 16.3 | 16.6 | 22% | 6.9% |
| 2016-12-31 | 90.3 | 26% | 19.5 | 25.8 | 29% | 7.4% |
| 2017-12-31 | 110.9 | 24% | 12.7 | 23.9 | 22% | 6.9% |
| 2018-12-31 | 136.8 | 20% | 30.7 | 22.8 | 17% | 6.8% |
| 2019-12-31 | 161.9 | 21% | 34.3 | 31.0 | 19% | 6.7% |
| 2020-12-31 | 182.5 | 23% | 40.3 | 42.8 | 23% | 7.1% |
| 2021-12-31 | 257.6 | 31% | 76.0 | 67.0 | 26% | 6.0% |
| 2023-12-31 | 307.4 | 27% | 73.8 | 69.5 | 23% | 7.3% |
| 2024-12-31 | 350.0 | 32% | 100.1 | 72.8 | 21% | 6.5% |
| 2025-12-31 | 402.8 | 32% | 132.2 | 73.3 | 18% | 6.2% |

### META — Meta Platforms, Inc.  |  Phase 7 decision: **Advance**

*Largest social graph and ad targeting scale across Facebook, Instagram, WhatsApp.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $201.0bn, CAGR 24.7% (last 3 yrs 19.9%); net income CAGR last 3 yrs 37.6%; 3-yr diluted EPS CAGR 39.8%.
- **Profitability:** operating margin 41% (10-yr range 25% to 50%); net margin 30%; gross margin n/a.
- **Cash:** FCF $46.1bn (23% of revenue vs 42% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 92%; SBC 10.2% of revenue.
- **Balance sheet:** debt $58.7bn, cash $35.9bn, net debt $22.9bn; debt/equity 0.27x; interest cover 71x; current ratio 2.60x; goodwill+intangibles 8% of assets; ROE 28%; ROIC (my estimate) 24%.
- **Capital return (5 yrs):** buybacks $148.6bn, dividends $10.4bn = 79% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change -4.7%.
- **Management and capital allocation (data plus judgement):** Aggressive buybacks, but SBC is about 10% of revenue and Reality Labs losses continue; capex rising. Capital allocation has been mixed.
- **Main risks:** Regulatory/privacy action; teen-safety litigation; youth engagement shifts; AI capex return; founder control (governance).
- **Thesis invalidators:** Engagement or ad pricing declines, or AI/metaverse spending fails to earn a return.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 27.6 | 45% | 10.2 | 11.6 | 42% | 11.6% |
| 2017-12-31 | 40.7 | 50% | 15.9 | 17.5 | 43% | 9.2% |
| 2018-12-31 | 55.8 | 45% | 22.1 | 15.4 | 28% | 7.4% |
| 2019-12-31 | 70.7 | 34% | 18.5 | 21.2 | 30% | 6.8% |
| 2020-12-31 | 86.0 | 38% | 29.1 | 23.6 | 27% | 7.6% |
| 2021-12-31 | 117.9 | 40% | 39.4 | 39.0 | 33% | 7.8% |
| 2022-12-31 | 116.6 | 25% | 23.2 | 19.3 | 17% | 10.3% |
| 2023-12-31 | 134.9 | 35% | 39.1 | 44.1 | 33% | 10.4% |
| 2024-12-31 | 164.5 | 42% | 62.4 | 54.1 | 33% | 10.1% |
| 2025-12-31 | 201.0 | 41% | 60.5 | 46.1 | 23% | 10.2% |

### ADBE — Adobe Inc.  |  Phase 7 decision: **Advance**

*Creative and document software (Photoshop, Acrobat, Creative Cloud) with entrenched workflows.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $23.8bn, CAGR 16.8% (last 3 yrs 10.5%); net income CAGR last 3 yrs 14.5%; 3-yr diluted EPS CAGR 18.2%.
- **Profitability:** operating margin 37% (10-yr range 26% to 37%); net margin 30%; gross margin 89%.
- **Cash:** FCF $9.9bn (41% of revenue vs 34% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 141%; SBC 8.2% of revenue.
- **Balance sheet:** debt $6.2bn, cash $5.4bn, net debt $0.8bn; debt/equity 0.53x; interest cover 33x; current ratio 1.00x; goodwill+intangibles 44% of assets; ROE 61%; ROIC (my estimate) 57%.
- **Capital return (5 yrs):** buybacks $35.7bn, dividends $0.0bn = 92% of cumulative FCF; acquisitions $2.8bn (7% of FCF); 3-yr diluted share change -9.3%.
- **Management and capital allocation (data plus judgement):** Strong buyback discipline: shares down about 9% over three years; SBC about 8% of revenue; an earlier large acquisition was abandoned.
- **Main risks:** Generative-AI tools lowering barriers to creative software; seat-based pricing pressure; competition from Canva and Figma-style tools.
- **Thesis invalidators:** Net new subscription growth stalls or pricing power erodes.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-02 | 5.9 | 26% | 1.2 | 2.0 | 34% | 6.0% |
| 2017-12-01 | 7.3 | 30% | 1.7 | 2.7 | 37% | 6.2% |
| 2018-11-30 | 9.0 | 31% | 2.6 | 3.8 | 42% | 6.8% |
| 2019-11-29 | 11.2 | 29% | 3.0 | 4.0 | 36% | 7.1% |
| 2020-11-27 | 12.9 | 33% | 5.3 | 5.3 | 41% | 7.1% |
| 2021-12-03 | 15.8 | 37% | 4.8 | 6.9 | 44% | 6.8% |
| 2022-12-02 | 17.6 | 35% | 4.8 | 7.4 | 42% | 8.2% |
| 2023-12-01 | 19.4 | 34% | 5.4 | 6.9 | 36% | 8.9% |
| 2024-11-29 | 21.5 | 31% | 5.6 | 7.9 | 37% | 8.5% |
| 2025-11-28 | 23.8 | 37% | 7.1 | 9.9 | 41% | 8.2% |

### INTU — Intuit Inc.  |  Phase 7 decision: **Advance**

*TurboTax, QuickBooks, Credit Karma, Mailchimp: small-business and consumer finance ecosystems with high switching costs.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $21.4bn, CAGR 17.1% (last 3 yrs 14.3%); net income CAGR last 3 yrs 24.2%; 3-yr diluted EPS CAGR 25.0%.
- **Profitability:** operating margin 27% (10-yr range 20% to 28%); net margin 21%; gross margin n/a.
- **Cash:** FCF $8.7bn (40% of revenue vs 29% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 178%; SBC 9.6% of revenue.
- **Balance sheet:** debt $7.7bn, cash $4.7bn, net debt $3.0bn; debt/equity 0.40x; interest cover 23x; current ratio 1.51x; goodwill+intangibles 38% of assets; ROE 24%; ROIC (my estimate) 20%.
- **Capital return (5 yrs):** buybacks $14.0bn, dividends $5.2bn = 69% of cumulative FCF; acquisitions $6.0bn (21% of FCF); 3-yr diluted share change -2.1%.
- **Management and capital allocation (data plus judgement):** Meaningful acquisitions (Credit Karma, Mailchimp) and steady buybacks; SBC about 10% of revenue.
- **Main risks:** Free-filing competition and government options; AI-driven alternatives; integration of acquisitions.
- **Thesis invalidators:** Tax and small-business franchises lose pricing power; acquisitions fail to earn their cost.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-07-31 | 5.2 | 27% | 1.0 | 1.5 | 29% | 6.3% |
| 2018-07-31 | 6.0 | 26% | 1.3 | 2.1 | 34% | 6.3% |
| 2019-07-31 | 6.8 | 27% | 1.6 | 2.2 | 33% | 5.9% |
| 2020-07-31 | 7.7 | 28% | 1.8 | 2.4 | 31% | 5.7% |
| 2021-07-31 | 9.6 | 26% | 2.1 | 3.2 | 33% | 7.8% |
| 2022-07-31 | 12.7 | 20% | 2.1 | 3.7 | 29% | 10.3% |
| 2023-07-31 | 14.4 | 22% | 2.4 | 4.8 | 34% | 11.9% |
| 2024-07-31 | 16.3 | 22% | 3.0 | 4.7 | 29% | 11.9% |
| 2025-07-31 | 18.8 | 26% | 3.9 | 6.1 | 33% | 10.5% |
| 2026-07-31 | 21.4 | 27% | 4.6 | 8.7 | 40% | 9.6% |

### FTNT — Fortinet, Inc.  |  Phase 7 decision: **Advance**

*Integrated security hardware and software with proprietary chips; cost advantage.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $6.8bn, CAGR 20.4% (last 3 yrs 15.5%); net income CAGR last 3 yrs 29.3%; 3-yr diluted EPS CAGR 31.7%.
- **Profitability:** operating margin 31% (10-yr range 3% to 31%); net margin 27%; gross margin 80%.
- **Cash:** FCF $2.2bn (33% of revenue vs 22% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 149%; SBC 4.1% of revenue.
- **Balance sheet:** debt $1.0bn, cash $2.5bn, net debt $-1.5bn; debt/equity 0.81x; interest cover 104x; current ratio 1.17x; goodwill+intangibles 3% of assets; ROE 150%; ROIC (my estimate) n/a.
- **Capital return (5 yrs):** buybacks $6.5bn, dividends $0.0bn = 77% of cumulative FCF; acquisitions $0.4bn (5% of FCF); 3-yr diluted share change -5.1%.
- **Management and capital allocation (data plus judgement):** Large buybacks, low debt, SBC about 4% of revenue.
- **Main risks:** Firewall refresh cycle; competition from Palo Alto, Zscaler and cloud-native vendors; billings volatility.
- **Thesis invalidators:** Firewall demand falls and subscription revenue does not make up for it.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 1.3 | 3% | 0.0 | 0.3 | 22% | 9.6% |
| 2017-12-31 | 1.5 | 7% | 0.0 | 0.5 | 31% | 9.2% |
| 2018-12-31 | 1.8 | 13% | 0.3 | 0.6 | 32% | 9.0% |
| 2019-12-31 | 2.2 | 16% | 0.3 | 0.7 | 33% | 8.0% |
| 2020-12-31 | 2.6 | 20% | 0.5 | 1.0 | 37% | 7.4% |
| 2021-12-31 | 3.3 | 19% | 0.6 | 1.2 | 36% | 6.2% |
| 2022-12-31 | 4.4 | 22% | 0.9 | 1.4 | 33% | 4.9% |
| 2023-12-31 | 5.3 | 23% | 1.1 | 1.7 | 33% | 4.7% |
| 2024-12-31 | 6.0 | 30% | 1.7 | 1.9 | 32% | 4.3% |
| 2025-12-31 | 6.8 | 31% | 1.9 | 2.2 | 33% | 4.1% |

### AVGO — Broadcom Inc.  |  Phase 7 decision: **Advance, flagged**

*Custom AI accelerators and networking for hyperscalers plus infrastructure software (VMware) with sticky customers.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $63.9bn, CAGR 19.1% (last 3 yrs 24.4%); net income CAGR last 3 yrs 26.2%; 3-yr diluted EPS CAGR 21.6%.
- **Profitability:** operating margin 40% (10-yr range -3% to 45%); net margin 36%; gross margin 68%.
- **Cash:** FCF $26.9bn (42% of revenue vs 20% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 182%; SBC 11.8% of revenue.
- **Balance sheet:** debt $3.2bn, cash $16.2bn, net debt $-13.0bn; debt/equity n/a; interest cover 8x; current ratio 1.71x; goodwill+intangibles 76% of assets; ROE n/a; ROIC (my estimate) n/a.
- **Capital return (5 yrs):** buybacks $22.4bn, dividends $41.2bn = 68% of cumulative FCF; acquisitions $26.3bn (28% of FCF); 3-yr diluted share change 14.7%.
- **Management and capital allocation (data plus judgement):** Acquisition-driven (VMware, earlier CA, Symantec enterprise); strong FCF funds debt paydown and dividends. SBC about 12% of revenue.
- **Main risks:** Customer concentration among a few hyperscalers; goodwill is most of assets; VMware pricing backlash; AI-cycle volatility.
- **Thesis invalidators:** A key AI customer shifts spend in-house; VMware customer attrition.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-10-30 | 13.2 | -3% | -1.9 | 2.7 | 20% | 5.1% |
| 2017-10-29 | 17.6 | 13% | 1.8 | 5.5 | 31% | 5.2% |
| 2018-11-04 | 20.8 | 25% | 12.6 | 8.2 | 40% | 5.9% |
| 2019-11-03 | 22.6 | 15% | 2.7 | 9.3 | 41% | 9.7% |
| 2020-11-01 | 23.9 | 17% | 3.0 | 11.6 | 49% | 8.3% |
| 2021-10-31 | 27.4 | 31% | 6.7 | 13.3 | 49% | 6.2% |
| 2022-10-30 | 33.2 | 43% | 11.5 | 16.3 | 49% | 4.6% |
| 2023-10-29 | 35.8 | 45% | 14.1 | 17.6 | 49% | 6.1% |
| 2024-11-03 | 51.6 | 26% | 5.9 | 19.4 | 38% | 11.1% |
| 2025-11-02 | 63.9 | 40% | 23.1 | 26.9 | 42% | 11.8% |

### ADI — Analog Devices, Inc.  |  Phase 7 decision: **Advance, flagged**

*Analog and mixed-signal chips with long design cycles, broad customers, and industrial/automotive focus.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $15.2bn, CAGR 12.5% (last 3 yrs 7.2%); net income CAGR last 3 yrs 14.7%; 3-yr diluted EPS CAGR 15.9%.
- **Profitability:** operating margin 39% (10-yr range 22% to 39%); net margin 33%; gross margin 67%.
- **Cash:** FCF $5.5bn (36% of revenue vs 18% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 147%; SBC 2.4% of revenue.
- **Balance sheet:** debt $11.1bn, cash $4.9bn, net debt $6.2bn; debt/equity 0.33x; interest cover 16x; current ratio 1.84x; goodwill+intangibles 68% of assets; ROE 15%; ROIC (my estimate) 13%.
- **Capital return (5 yrs):** buybacks $11.6bn, dividends $9.0bn = 102% of cumulative FCF; acquisitions $1.6bn (8% of FCF); 3-yr diluted share change -3.3%.
- **Management and capital allocation (data plus judgement):** Maxim acquisition raised goodwill; steady dividend and buybacks.
- **Main risks:** Industrial cycle; China exposure; inventory swings; revenue growth has been slower over the last three years.
- **Thesis invalidators:** Industrial recovery fails to materialise or pricing power weakens.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-10-28 | 5.2 | 22% | 0.8 | 1.0 | 18% | 2.0% |
| 2018-11-03 | 6.2 | 31% | 1.5 | 2.2 | 35% | 2.4% |
| 2019-11-02 | 6.0 | 29% | 1.4 | 2.0 | 33% | 2.5% |
| 2020-10-31 | 5.6 | 27% | 1.2 | 1.8 | 33% | 2.7% |
| 2021-10-30 | 7.3 | 23% | 1.4 | 2.4 | 33% | 3.3% |
| 2022-10-29 | 12.0 | 27% | 2.7 | 3.8 | 31% | 2.7% |
| 2023-10-28 | 12.3 | 31% | 3.3 | 3.6 | 29% | 2.4% |
| 2024-11-02 | 9.4 | 22% | 1.6 | 3.1 | 33% | 2.8% |
| 2025-11-01 | 11.0 | 27% | 2.3 | 4.3 | 39% | 2.9% |
| 2026-10-31 | 15.2 | 39% | 5.0 | 5.5 | 36% | 2.4% |

### NVDA — Nvidia Corp  |  Phase 7 decision: **Advance, flagged**

*Leading AI accelerator platform with the CUDA software ecosystem.*

- **Growth (fiscal years 2016–2026, 9 yrs):** revenue $215.9bn, CAGR 51.9% (last 3 yrs 100.0%); net income CAGR last 3 yrs 201.8%; 3-yr diluted EPS CAGR 206.6%.
- **Profitability:** operating margin 60% (10-yr range 15% to 62%); net margin 56%; gross margin 71%.
- **Cash:** FCF $96.7bn (45% of revenue vs n/a at start of window); positive in 5/5 years; FCF/net income (5-yr avg) 85%; SBC 3.0% of revenue.
- **Balance sheet:** debt $8.5bn, cash $10.6bn, net debt $-2.1bn; debt/equity 0.05x; interest cover 503x; current ratio 3.91x; goodwill+intangibles 12% of assets; ROE 76%; ROIC (my estimate) 71%.
- **Capital return (5 yrs):** buybacks $93.4bn, dividends $3.0bn = 49% of cumulative FCF; acquisitions $2.9bn (1% of FCF); 3-yr diluted share change -2.2%.
- **Management and capital allocation (data plus judgement):** Shares roughly flat over three years; low SBC; no debt problem; heavy buybacks recently. Capital allocation is not the risk.
- **Main risks:** Margins at about four times their 10-year start; customer concentration; export controls; custom-chip competition; the cyclicality seen in past semiconductor booms.
- **Thesis invalidators:** AI capex growth stalls, or a major customer builds alternatives at scale.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-01-31 | 5.0 | 15% | 0.6 | n/a | n/a | 4.1% |
| 2017-01-29 | 6.9 | 28% | 1.7 | n/a | n/a | 3.6% |
| 2018-01-28 | 9.7 | 33% | 3.0 | n/a | n/a | 4.0% |
| 2020-01-26 | 10.9 | 26% | 2.8 | n/a | n/a | 7.7% |
| 2021-01-31 | 16.7 | 27% | 4.3 | n/a | n/a | 8.4% |
| 2022-01-30 | 26.9 | 37% | 9.8 | 8.1 | 30% | 7.4% |
| 2023-01-29 | 27.0 | 16% | 4.4 | 3.8 | 14% | 10.0% |
| 2024-01-28 | 60.9 | 54% | 29.8 | 27.0 | 44% | 5.8% |
| 2025-01-26 | 130.5 | 62% | 72.9 | 60.9 | 47% | 3.6% |
| 2026-01-25 | 215.9 | 60% | 120.1 | 96.7 | 45% | 3.0% |

### ISRG — Intuitive Surgical, Inc.  |  Phase 7 decision: **Advance**

*da Vinci robotic surgery: installed base, training, procedure data and consumables create switching costs.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $10.1bn, CAGR 15.7% (last 3 yrs 17.4%); net income CAGR last 3 yrs 29.3%; 3-yr diluted EPS CAGR 29.2%.
- **Profitability:** operating margin 29% (10-yr range 24% to 35%); net margin 28%; gross margin 66%.
- **Cash:** FCF $2.5bn (25% of revenue vs 38% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 72%; SBC 7.8% of revenue.
- **Balance sheet:** debt $0.0bn, cash $3.4bn, net debt $-3.4bn; debt/equity 0.00x; interest cover n/a; current ratio 4.87x; goodwill+intangibles 2% of assets; ROE 16%; ROIC (my estimate) 18%.
- **Capital return (5 yrs):** buybacks $5.3bn, dividends $0.0bn = 73% of cumulative FCF; acquisitions $0.1bn (1% of FCF); 3-yr diluted share change 0.2%.
- **Management and capital allocation (data plus judgement):** No debt, modest buybacks, SBC about 8% of revenue.
- **Main risks:** Competition from new robotic systems; procedure-volume cycles; pricing pressure from hospitals; tariffs and component costs.
- **Thesis invalidators:** Procedure growth slows sharply or a competitor wins meaningful share.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 2.7 | 35% | 0.7 | 1.0 | 38% | 6.6% |
| 2017-12-31 | 3.1 | 34% | 0.7 | 1.0 | 30% | 6.7% |
| 2018-12-31 | 3.7 | 32% | 1.1 | 1.0 | 26% | 7.0% |
| 2019-12-31 | 4.5 | 31% | 1.4 | 1.2 | 26% | 7.5% |
| 2020-12-31 | 4.4 | 24% | 1.1 | 1.1 | 26% | 9.1% |
| 2021-12-31 | 5.7 | 32% | 1.7 | 1.7 | 31% | 7.9% |
| 2022-12-31 | 6.2 | 25% | 1.3 | 1.0 | 15% | 8.2% |
| 2023-12-31 | 7.1 | 25% | 1.8 | 0.7 | 11% | 8.3% |
| 2024-12-31 | 8.4 | 28% | 2.3 | 1.3 | 16% | 8.1% |
| 2025-12-31 | 10.1 | 29% | 2.9 | 2.5 | 25% | 7.8% |

### VRTX — Vertex Pharmaceuticals Inc / Ma  |  Phase 7 decision: **Advance**

*Near-monopoly in cystic fibrosis drugs with a growing pipeline.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $12.0bn, CAGR 24.2% (last 3 yrs 10.4%); net income CAGR last 3 yrs 6.0%; 3-yr diluted EPS CAGR 6.1%.
- **Profitability:** operating margin 35% (10-yr range -2% to 48%); net margin 33%; gross margin n/a.
- **Cash:** FCF $3.2bn (27% of revenue vs 11% at start of window); positive in 9/10 years; FCF/net income (5-yr avg) 98%; SBC 5.7% of revenue.
- **Balance sheet:** debt $0.0bn, cash $5.1bn, net debt $-5.1bn; debt/equity 0.00x; interest cover 314x; current ratio 2.90x; goodwill+intangibles 6% of assets; ROE 21%; ROIC (my estimate) 26%.
- **Capital return (5 yrs):** buybacks $5.0bn, dividends $0.0bn = 42% of cumulative FCF; acquisitions $0.3bn (2% of FCF); 3-yr diluted share change -0.4%.
- **Management and capital allocation (data plus judgement):** No debt; internal R&D and some acquisitions; moderate SBC.
- **Main risks:** Concentration in one franchise; patent expiries later in the decade; pipeline failures (pain, kidney, diabetes programmes).
- **Thesis invalidators:** CF franchise erodes before new products scale.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 1.7 | 1% | -0.1 | 0.2 | 11% | 14.1% |
| 2017-12-31 | 2.5 | 5% | 0.3 | 0.7 | 30% | 11.8% |
| 2018-12-31 | 3.0 | 21% | 2.1 | 1.2 | 39% | 10.7% |
| 2019-12-31 | 4.2 | 29% | 1.2 | 1.5 | 36% | 8.7% |
| 2020-12-31 | 6.2 | 46% | 2.7 | 3.0 | 48% | 6.9% |
| 2021-12-31 | 7.6 | 37% | 2.3 | 2.4 | 32% | 5.8% |
| 2022-12-31 | 8.9 | 48% | 3.3 | 3.9 | 44% | 5.5% |
| 2023-12-31 | 9.9 | 39% | 3.6 | 3.3 | 34% | 5.9% |
| 2024-12-31 | 11.0 | -2% | -0.5 | -0.8 | -7% | 6.3% |
| 2025-12-31 | 12.0 | 35% | 4.0 | 3.2 | 27% | 5.7% |

### RMD — Resmed Inc.  |  Phase 7 decision: **Advance**

*Sleep-apnea devices and masks with recurring consumable revenue and a large installed base.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $5.7bn, CAGR 11.8% (last 3 yrs 10.2%); net income CAGR last 3 yrs 19.3%; 3-yr diluted EPS CAGR 19.6%.
- **Profitability:** operating margin 33% (10-yr range 21% to 33%); net margin 27%; gross margin 61%.
- **Cash:** FCF $1.6bn (29% of revenue vs 17% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 89%; SBC 1.8% of revenue.
- **Balance sheet:** debt $0.4bn, cash $1.5bn, net debt $-1.1bn; debt/equity 0.06x; interest cover n/a; current ratio 3.10x; goodwill+intangibles 32% of assets; ROE 23%; ROIC (my estimate) 27%.
- **Capital return (5 yrs):** buybacks $1.2bn, dividends $1.4bn = 48% of cumulative FCF; acquisitions $1.7bn (31% of FCF); 3-yr diluted share change -1.0%.
- **Management and capital allocation (data plus judgement):** Low debt, steady buybacks and dividends.
- **Main risks:** GLP-1 weight-loss drugs may reduce sleep-apnea prevalence or demand; reimbursement; competition.
- **Thesis invalidators:** Evidence that GLP-1 use is materially cutting new device starts.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-06-30 | 2.1 | 21% | 0.3 | 0.4 | 17% | 2.2% |
| 2018-06-30 | 2.3 | 23% | 0.3 | 0.4 | 19% | 2.1% |
| 2019-06-30 | 2.6 | 22% | 0.4 | 0.4 | 15% | 2.0% |
| 2020-06-30 | 3.0 | 27% | 0.6 | 0.7 | 24% | 1.9% |
| 2021-06-30 | 3.2 | 28% | 0.5 | 0.6 | 20% | 2.0% |
| 2022-06-30 | 3.6 | 28% | 0.8 | 0.2 | 6% | 1.8% |
| 2023-06-30 | 4.2 | 27% | 0.9 | 0.6 | 14% | 1.7% |
| 2024-06-30 | 4.7 | 28% | 1.0 | 1.3 | 28% | 1.7% |
| 2025-06-30 | 5.1 | 33% | 1.4 | 1.7 | 32% | 1.8% |
| 2026-06-30 | 5.7 | 33% | 1.5 | 1.6 | 29% | 1.8% |

### LLY — Eli Lilly And Company  |  Phase 7 decision: **Advance**

*Leading GLP-1/obesity and diabetes franchise, large pipeline, manufacturing scale.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $65.2bn, CAGR 13.3% (last 3 yrs 31.7%); net income CAGR last 3 yrs 49.0%; 3-yr diluted EPS CAGR 49.3%.
- **Profitability:** operating margin n/a (10-yr range n/a to n/a); net margin 32%; gross margin n/a.
- **Cash:** FCF $9.0bn (14% of revenue vs 18% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 59%; SBC 1.0% of revenue.
- **Balance sheet:** debt $42.5bn, cash $7.3bn, net debt $35.2bn; debt/equity 1.60x; interest cover n/a; current ratio 1.58x; goodwill+intangibles 11% of assets; ROE 78%; ROIC (my estimate) n/a.
- **Capital return (5 yrs):** buybacks $10.1bn, dividends $20.8bn = 122% of cumulative FCF; acquisitions $1.1bn (4% of FCF); 3-yr diluted share change -0.6%.
- **Management and capital allocation (data plus judgement):** Heavy capex build; debt rising; buybacks modest. Strong execution to date.
- **Main risks:** Pricing and reimbursement pressure; competition from Novo and new entrants; capex and supply risk; valuation is the main question.
- **Thesis invalidators:** Obesity-drug pricing falls sharply or safety issues emerge.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 21.2 | n/a | 2.7 | 3.8 | 18% | 1.2% |
| 2017-12-31 | 20.0 | n/a | -0.2 | 4.5 | 23% | 1.4% |
| 2018-12-31 | 21.5 | n/a | 3.2 | 4.3 | 20% | 1.3% |
| 2019-12-31 | 22.3 | n/a | 8.3 | 3.8 | 17% | 1.4% |
| 2020-12-31 | 24.5 | n/a | 6.2 | 5.1 | 21% | 1.3% |
| 2021-12-31 | 28.3 | n/a | 5.6 | 6.1 | 21% | 1.2% |
| 2022-12-31 | 28.5 | n/a | 6.2 | 5.7 | 20% | 1.3% |
| 2023-12-31 | 34.1 | n/a | 5.2 | 0.8 | 2% | 1.8% |
| 2024-12-31 | 45.0 | n/a | 10.6 | 3.8 | 8% | 1.4% |
| 2025-12-31 | 65.2 | n/a | 20.6 | 9.0 | 14% | 1.0% |

### COST — Costco Wholesale Corp /New  |  Phase 7 decision: **Advance**

*Membership warehouse model with low prices, high loyalty, scale buying.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $303.2bn, CAGR 10.0% (last 3 yrs 7.8%); net income CAGR last 3 yrs 13.6%; 3-yr diluted EPS CAGR 13.6%.
- **Profitability:** operating margin 4% (10-yr range 3% to 4%); net margin 3%; gross margin n/a.
- **Cash:** FCF $9.4bn (3% of revenue vs n/a at start of window); positive in 9/9 years; FCF/net income (5-yr avg) 91%; SBC 0.3% of revenue.
- **Balance sheet:** debt $6.2bn, cash $20.2bn, net debt $-14.0bn; debt/equity 0.17x; interest cover 81x; current ratio 1.06x; goodwill+intangibles 1% of assets; ROE 26%; ROIC (my estimate) 40%.
- **Capital return (5 yrs):** buybacks $3.6bn, dividends $16.4bn = 59% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change -0.0%.
- **Management and capital allocation (data plus judgement):** Net cash; special dividends; low SBC; share count flat.
- **Main risks:** Thin margins mean limited room for error; valuation is usually high; tariffs and consumer slowdown.
- **Thesis invalidators:** Membership renewal or traffic declines.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-09-03 | 129.0 | 3% | 2.7 | n/a | n/a | 0.4% |
| 2018-09-02 | 141.6 | 3% | 3.1 | 2.8 | 2% | 0.4% |
| 2019-09-01 | 152.7 | 3% | 3.7 | 3.4 | 2% | 0.4% |
| 2020-08-30 | 166.8 | 3% | 4.0 | 6.1 | 4% | 0.4% |
| 2021-08-29 | 195.9 | 3% | 5.0 | 5.4 | 3% | 0.3% |
| 2022-08-28 | 227.0 | 3% | 5.8 | 3.5 | 2% | 0.3% |
| 2023-09-03 | 242.3 | 3% | 6.3 | 6.7 | 3% | 0.3% |
| 2024-09-01 | 254.5 | 4% | 7.4 | 6.6 | 3% | 0.3% |
| 2025-08-31 | 275.2 | 4% | 8.1 | 7.8 | 3% | 0.3% |
| 2026-08-30 | 303.2 | 4% | 9.2 | 9.4 | 3% | 0.3% |

### CPRT — Copart, Inc.  |  Phase 7 decision: **Advance**

*Online salvage vehicle auctions with network effects between buyers and sellers and scarce physical yard capacity.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $4.7bn, CAGR 13.9% (last 3 yrs 6.4%); net income CAGR last 3 yrs 6.2%; 3-yr diluted EPS CAGR 6.6%.
- **Profitability:** operating margin 35% (10-yr range 32% to 42%); net margin 32%; gross margin n/a.
- **Cash:** FCF $1.3bn (27% of revenue vs 22% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 76%; SBC 0.8% of revenue.
- **Balance sheet:** debt $0.0bn, cash $0.0bn, net debt $0.0bn; debt/equity n/a; interest cover n/a; current ratio 7.91x; goodwill+intangibles 6% of assets; ROE n/a; ROIC (my estimate) n/a.
- **Capital return (5 yrs):** buybacks $1.6bn, dividends $0.0bn = 32% of cumulative FCF; acquisitions $0.1bn (2% of FCF); 3-yr diluted share change -1.0%.
- **Management and capital allocation (data plus judgement):** Net cash; no dividend; heavy buybacks; low SBC.
- **Main risks:** Insurance total-loss rates and accident volumes; EV-related changes; competition from IAA/Ritchie Bros.
- **Thesis invalidators:** Auction volumes or pricing decline.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-07-31 | 1.4 | 32% | 0.4 | 0.3 | 22% | 1.4% |
| 2018-07-31 | 1.8 | 32% | 0.4 | 0.2 | 14% | 1.3% |
| 2019-07-31 | 2.0 | 35% | 0.6 | 0.3 | 13% | 1.1% |
| 2020-07-31 | 2.2 | 37% | 0.7 | 0.3 | 15% | 1.1% |
| 2021-07-31 | 2.7 | 42% | 0.9 | 0.5 | 20% | 1.5% |
| 2022-07-31 | 3.5 | 39% | 1.1 | 0.8 | 24% | 1.1% |
| 2023-07-31 | 3.9 | 38% | 1.2 | 0.8 | 22% | 1.0% |
| 2024-07-31 | 4.2 | 37% | 1.4 | 1.0 | 23% | 0.8% |
| 2025-07-31 | 4.6 | 37% | 1.6 | 1.2 | 26% | 0.8% |
| 2026-07-31 | 4.7 | 35% | 1.5 | 1.3 | 27% | 0.8% |

### JPM — Jpmorgan Chase & Co  |  Phase 7 decision: **Advance, conditional**

*Largest US bank: scale, diversified lines, deposit franchise.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $182.4bn, CAGR 7.3% (last 3 yrs 12.3%); net income CAGR last 3 yrs 14.8%; 3-yr diluted EPS CAGR 18.3%.
- **Profitability:** operating margin n/a (10-yr range n/a to n/a); net margin 31%; gross margin n/a.
- **Balance sheet:** debt $0.0bn, cash $0.0bn, net debt $0.0bn; debt/equity 0.00x; interest cover n/a; current ratio n/a; goodwill+intangibles 1% of assets; ROE 16%; ROIC (my estimate) n/a.
- **Management and capital allocation (data plus judgement):** Consistent buybacks; strong capital. Cash-flow-based metrics do not apply.
- **Main risks:** Credit cycle; net interest margin; regulation; rising rates and widening credit spreads.
- **Thesis invalidators:** Credit losses rise sharply or returns on tangible equity fall below peers.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 96.6 | n/a | 24.7 | n/a | n/a | 2.0% |
| 2017-12-31 | 100.7 | n/a | 24.4 | n/a | n/a | 2.1% |
| 2018-12-31 | 108.8 | n/a | 32.5 | n/a | n/a | 2.1% |
| 2019-12-31 | 115.7 | n/a | 36.4 | n/a | n/a | 1.9% |
| 2020-12-31 | 120.0 | n/a | 29.1 | n/a | n/a | 2.0% |
| 2021-12-31 | 121.6 | n/a | 48.3 | n/a | n/a | 2.4% |
| 2022-12-31 | 128.7 | n/a | 37.7 | n/a | n/a | 2.2% |
| 2023-12-31 | 158.1 | n/a | 49.6 | n/a | n/a | 2.0% |
| 2024-12-31 | 177.6 | n/a | 58.5 | n/a | n/a | 2.0% |
| 2025-12-31 | 182.4 | n/a | 57.0 | n/a | n/a | 2.0% |

### PGR — Progressive Corp/Oh/  |  Phase 7 decision: **Advance, conditional**

*Direct-to-consumer auto insurer with pricing and data-science edge, low cost structure.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $87.7bn, CAGR 15.8% (last 3 yrs 20.9%); net income CAGR last 3 yrs 150.2%; 3-yr diluted EPS CAGR 153.5%.
- **Profitability:** operating margin n/a (10-yr range n/a to n/a); net margin 13%; gross margin n/a.
- **Cash:** FCF $17.2bn (20% of revenue vs 11% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 345%; SBC 0.2% of revenue.
- **Balance sheet:** debt $0.0bn, cash $0.0bn, net debt $0.0bn; debt/equity 0.00x; interest cover n/a; current ratio n/a; goodwill+intangibles 0% of assets; ROE 37%; ROIC (my estimate) n/a.
- **Capital return (5 yrs):** buybacks $0.0bn, dividends $7.8bn = 14% of cumulative FCF; acquisitions $0.3bn (1% of FCF); 3-yr diluted share change 0.2%.
- **Management and capital allocation (data plus judgement):** Variable dividend, no acquisitions, conservative balance sheet.
- **Main risks:** Underwriting cycle; catastrophe losses; auto-claims inflation; three-year earnings growth is flattered by a weak starting year.
- **Thesis invalidators:** Combined ratio rises persistently above peers.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 23.4 | n/a | 1.0 | 2.5 | 11% | n/a |
| 2017-12-31 | 26.8 | n/a | 1.6 | 3.6 | 13% | n/a |
| 2018-12-31 | 32.0 | n/a | 2.6 | 6.0 | 19% | n/a |
| 2019-12-31 | 39.0 | n/a | 4.0 | 5.9 | 15% | n/a |
| 2020-12-31 | 42.7 | n/a | 5.7 | 6.7 | 16% | n/a |
| 2021-12-31 | 47.7 | n/a | 3.4 | 7.5 | 16% | n/a |
| 2022-12-31 | 49.6 | n/a | 0.7 | 6.6 | 13% | n/a |
| 2023-12-31 | 62.1 | n/a | 3.9 | 10.4 | 17% | 0.2% |
| 2024-12-31 | 75.4 | n/a | 8.5 | 14.8 | 20% | 0.2% |
| 2025-12-31 | 87.7 | n/a | 11.3 | 17.2 | 20% | 0.2% |

### REGN — Regeneron Pharmaceuticals, Inc.  |  Phase 7 decision: **Watchlist**

*Eylea, Dupixent royalties, a strong antibody platform.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $14.3bn, CAGR 12.8% (last 3 yrs 5.6%); net income CAGR last 3 yrs 1.3%; 3-yr diluted EPS CAGR 2.8%.
- **Profitability:** operating margin 25% (10-yr range 25% to 56%); net margin 31%; gross margin n/a.
- **Cash:** FCF $4.1bn (28% of revenue vs 20% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 91%; SBC 6.9% of revenue.
- **Balance sheet:** debt $2.0bn, cash $3.1bn, net debt $-1.1bn; debt/equity 0.06x; interest cover 82x; current ratio 4.13x; goodwill+intangibles 3% of assets; ROE 14%; ROIC (my estimate) 10%.
- **Capital return (5 yrs):** buybacks $12.0bn, dividends $0.4bn = 55% of cumulative FCF; acquisitions $0.3bn (1% of FCF); 3-yr diluted share change -4.3%.
- **Management and capital allocation (data plus judgement):** Large buybacks; no debt problem; R&D heavy.
- **Main risks:** Eylea erosion; Dupixent dependence; margin down sharply from its 10-year peak; net income growth over three years only about 1%.
- **Thesis invalidators:** Core franchises keep declining and the pipeline does not replace them.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 4.9 | 27% | 0.9 | 1.0 | 20% | 11.5% |
| 2017-12-31 | 5.9 | 35% | 1.2 | 1.0 | 18% | 8.6% |
| 2018-12-31 | 5.1 | 49% | 2.4 | 1.8 | 35% | 8.3% |
| 2019-12-31 | 6.6 | 34% | 2.1 | 2.0 | 31% | 7.1% |
| 2020-12-31 | 8.5 | 42% | 3.5 | 2.0 | 24% | 5.1% |
| 2021-12-31 | 16.1 | 56% | 8.1 | 6.5 | 41% | 3.7% |
| 2022-12-31 | 12.2 | 39% | 4.3 | 4.4 | 36% | 6.0% |
| 2023-12-31 | 13.1 | 31% | 4.0 | 3.9 | 30% | 6.7% |
| 2024-12-31 | 14.2 | 28% | 4.4 | 3.7 | 26% | 6.9% |
| 2025-12-31 | 14.3 | 25% | 4.5 | 4.1 | 28% | 6.9% |

### UNP — Union Pacific Corp  |  Phase 7 decision: **Watchlist**

*Largest US railroad network, hard to replicate, pricing power.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $24.5bn, CAGR 2.3% (last 3 yrs -0.5%); net income CAGR last 3 yrs 0.7%; 3-yr diluted EPS CAGR 2.2%.
- **Profitability:** operating margin 40% (10-yr range 36% to 43%); net margin 29%; gross margin n/a.
- **Cash:** FCF $5.5bn (22% of revenue vs n/a at start of window); positive in 9/9 years; FCF/net income (5-yr avg) 83%; SBC 0.6% of revenue.
- **Balance sheet:** debt $31.8bn, cash $1.3bn, net debt $30.5bn; debt/equity 1.72x; interest cover 8x; current ratio 0.91x; goodwill+intangibles 0% of assets; ROE 39%; ROIC (my estimate) 16%.
- **Capital return (5 yrs):** buybacks $18.5bn, dividends $15.6bn = 122% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change -4.5%.
- **Management and capital allocation (data plus judgement):** Returns more than 100% of FCF via buybacks and dividends, funded partly by debt; low growth.
- **Main risks:** Volume stagnation; regulatory and merger changes; truck competition; margin already at the top of its range.
- **Thesis invalidators:** Pricing power fades or volume declines persist.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 19.9 | 36% | 4.2 | n/a | n/a | n/a |
| 2017-12-31 | 21.2 | 38% | 10.7 | 4.0 | 19% | n/a |
| 2018-12-31 | 22.8 | 37% | 6.0 | 5.2 | 23% | n/a |
| 2019-12-31 | 21.7 | 39% | 5.9 | 5.2 | 24% | n/a |
| 2020-12-31 | 19.5 | 40% | 5.3 | 5.6 | 29% | n/a |
| 2021-12-31 | 21.8 | 43% | 6.5 | 6.1 | 28% | n/a |
| 2022-12-31 | 24.9 | 40% | 7.0 | 5.7 | 23% | 0.4% |
| 2023-12-31 | 24.1 | 38% | 6.4 | 4.8 | 20% | 0.4% |
| 2024-12-31 | 24.2 | 40% | 6.7 | 5.9 | 24% | 0.5% |
| 2025-12-31 | 24.5 | 40% | 7.1 | 5.5 | 22% | 0.6% |

### KO — Coca Cola Co  |  Phase 7 decision: **Watchlist**

*Global beverage brand and distribution network.*

- **Growth (fiscal years 2016–2025, 9 yrs):** revenue $47.9bn, CAGR 1.5% (last 3 yrs 3.7%); net income CAGR last 3 yrs 11.2%; 3-yr diluted EPS CAGR 11.6%.
- **Profitability:** operating margin 29% (10-yr range 21% to 29%); net margin 27%; gross margin 62%.
- **Cash:** FCF $5.3bn (11% of revenue vs 16% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 78%; SBC 0.6% of revenue.
- **Balance sheet:** debt $0.0bn, cash $10.3bn, net debt $-10.3bn; debt/equity 0.00x; interest cover 8x; current ratio 1.46x; goodwill+intangibles 15% of assets; ROE 41%; ROIC (my estimate) 52%.
- **Capital return (5 yrs):** buybacks $6.4bn, dividends $40.0bn = 114% of cumulative FCF; acquisitions $0.0bn (0% of FCF); 3-yr diluted share change -0.9%.
- **Management and capital allocation (data plus judgement):** Dividends and buybacks have exceeded FCF over five years, funded by debt; net debt is significant. Growth is low.
- **Main risks:** Sugar regulation, GLP-1 impact on beverages, currency exposure, low growth.
- **Thesis invalidators:** Volume declines persist and leverage rises.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2016-12-31 | 41.9 | 21% | 6.5 | 6.5 | 16% | 0.6% |
| 2017-12-31 | 36.2 | 21% | 1.2 | 5.3 | 15% | 0.6% |
| 2018-12-31 | 34.3 | 27% | 6.4 | 6.1 | 18% | 0.7% |
| 2019-12-31 | 37.3 | 27% | 8.9 | 8.4 | 23% | 0.5% |
| 2020-12-31 | 33.0 | 27% | 7.7 | 8.7 | 26% | 0.4% |
| 2021-12-31 | 38.7 | 27% | 9.8 | 11.3 | 29% | 0.9% |
| 2022-12-31 | 43.0 | 25% | 9.5 | 9.5 | 22% | 0.8% |
| 2023-12-31 | 45.8 | 25% | 10.7 | 9.7 | 21% | 0.6% |
| 2024-12-31 | 47.1 | 21% | 10.6 | 4.7 | 10% | 0.6% |
| 2025-12-31 | 47.9 | 29% | 13.1 | 5.3 | 11% | 0.6% |

### PAYX — Paychex, Inc.  |  Phase 7 decision: **Watchlist**

*Small-business payroll and HR with recurring revenue.*

- **Growth (fiscal years 2017–2026, 9 yrs):** revenue $6.3bn, CAGR 8.2% (last 3 yrs 8.7%); net income CAGR last 3 yrs 4.2%; 3-yr diluted EPS CAGR 4.4%.
- **Profitability:** operating margin 40% (10-yr range 37% to 42%); net margin 28%; gross margin n/a.
- **Cash:** FCF $2.3bn (37% of revenue vs 28% at start of window); positive in 10/10 years; FCF/net income (5-yr avg) 109%; SBC 1.5% of revenue.
- **Balance sheet:** debt $4.6bn, cash $1.1bn, net debt $3.5bn; debt/equity 1.22x; interest cover 9x; current ratio 1.26x; goodwill+intangibles 38% of assets; ROE 47%; ROIC (my estimate) 27%.
- **Capital return (5 yrs):** buybacks $1.0bn, dividends $6.5bn = 86% of cumulative FCF; acquisitions $3.2bn (36% of FCF); 3-yr diluted share change -0.6%.
- **Management and capital allocation (data plus judgement):** Paycor acquisition adds leverage; high payout of FCF; slow earnings growth over three years.
- **Main risks:** Small-business employment; interest-rate float income falls if rates fall; competition from ADP and software vendors.
- **Thesis invalidators:** Client growth stalls or float income falls.

| FY end | Revenue | Op margin | Net income | FCF | FCF margin | SBC % rev |
|---|---|---|---|---|---|---|
| 2017-05-31 | 3.1 | 40% | n/a | 0.9 | 28% | 1.1% |
| 2018-05-31 | 3.3 | 39% | n/a | 1.1 | 34% | 1.3% |
| 2019-05-31 | 3.7 | 37% | n/a | 1.1 | 31% | 1.3% |
| 2020-05-31 | 4.0 | 37% | n/a | 1.3 | 33% | 1.2% |
| 2021-05-31 | 4.0 | 37% | n/a | 1.1 | 29% | 1.3% |
| 2022-05-31 | 4.6 | 40% | 1.4 | 1.5 | 32% | 1.2% |
| 2023-05-31 | 4.9 | 41% | 1.6 | 1.6 | 32% | 1.3% |
| 2024-05-31 | 5.1 | 42% | 1.7 | 1.7 | 34% | 1.2% |
| 2025-05-31 | 5.4 | 41% | 1.7 | 1.7 | 32% | 2.1% |
| 2026-05-31 | 6.3 | 40% | 1.8 | 2.3 | 37% | 1.5% |

