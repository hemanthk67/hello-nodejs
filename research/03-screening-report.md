# Phase 5–6: Market-Wide Screen and Stage 3 Shortlist

**Research date:** 2026-12-12  |  **Data:** SEC EDGAR XBRL annual (10-K) filings, latest fiscal years ending Nov 2025 – Oct 2026
**Status:** Quantitative fundamentals screen only. **No valuation has been applied** (no verified prices or estimates). A company on this list is a *candidate for deeper research*, not a recommendation.
**Not personalised financial advice.**

## 1. Funnel

| Stage | Count | What happened |
|---|---|---|
| 1. Initial universe | **276** US-listed companies | Large and mid-cap leaders across all 24 sectors, plus a small group of mid-cap compounders (data files in `research/data/`). 8 had unusable revenue data and were set aside (see section 5). |
| 2. Hard filters | **154 survive**, 114 eliminated, 8 data failures | Rules below. |
| 3. Detailed screening | **40 shortlisted** | 30 from the mechanical ranking, plus 10 overlay names (section 3). |
| 4. Institutional-grade research | 15–25 | Next step. Needs valuation inputs. |

**Hard filters (Stage 2).** Non-financials: FCF positive in at least 5 of 6 years; latest FCF margin at least 5%; FCF margin after stock-based comp (SBC) at least 5%; operating margin at least 8%; revenue CAGR (5y) at least 4%; net margin at least 3%; debt/FCF at most 6x. Financials: net income positive in at least 5 of 6 years; net margin at least 10%; ROE at least 10%; revenue CAGR at least 4%. Utilities and REITs (14 names) were **parked**, not rejected: FCF is the wrong lens for them, so they need FFO and regulatory analysis.

**Eliminations by reason:** FCF not positive in 5+ of 6 years: 27. Revenue CAGR below 4%: 19. FCF margin below 5%: 15. Debt/FCF above 6x: 15. Utilities/REITs parked: 14. Operating margin below 8%: 9. Financial-firm filters: 11. SBC-adjusted FCF margin below 5%: 4. Full list with reasons: `research/data/screen_eliminations.csv`.

**Ranking.** Survivors were ranked on a quantitative score (percentile-based): 5-year revenue growth, 3-year revenue growth, operating margin, SBC-adjusted FCF margin, 3-year average FCF margin and leverage; financials on growth, net margin and ROE. **This is not the 100-point framework in your brief.** That framework needs management, moat and valuation judgements, which come in Phases 7–9.

## 2. Known biases of this screen

- **It rewards growth and high margins.** NVDA, ANET, PLTR and MU top it. Those are also the names where "peak margin" and "durability unproven" flags fire. A high score is not a signal to buy.
- **It penalises thin-margin, high-quality businesses.** Costco and Walmart fail the FCF-margin filter (3% and 2%); Coca-Cola fails the debt filter; Procter & Gamble and J&J fail the growth filter; UnitedHealth, Amazon and Oracle fail on cash flow. Several of these are legitimate candidates for a moderate-risk plan, which is why the overlay exists.
- **Five-year windows start in 2020–21.** Booking and TJX growth rates are distorted by the pandemic base year.
- **Debt tagging varies.** Debt/FCF uses whichever long-term debt tag the filer reports; treat it as approximate.
- **Survivors list is not a buy list.** Size is measured by revenue only; market capitalisation could not be verified.

## 3. Stage 3 shortlist (40)

**Core (30):** top of the mechanical ranking, with at most seven names per sector group. Commodity-price businesses (Newmont) were left out of the core because their earnings follow the metal price rather than business quality; EOG stays as the best-economics energy name, flagged for peak-cycle risk.

**Overlay (10):** names that rank lower or fail a filter but are needed for a diversified, moderate-risk research list: **LLY, REGN, PGR, SPGI, JPM, UNP, COST, KO, GOOGL, META**. COST and KO failed hard filters (FCF margin below 5%; debt/FCF above 6x) and are included on purpose, as defensive quality compounders. Each overlay name must earn its place in Phase 7; the overlay is a decision to *look*, not to buy.

| # | Ticker | Company | Group | Rev CAGR 5y | Op margin | FCF margin | SBC-adj FCF | Debt/FCF | Basis | Flags |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | Nvidia Corp | Semiconductors | 67% | 60% | 45% | 42% | 0.1x | core | margin far above 5y-ago level (cyclical/peak risk); very high growth:  |
| 2 | ANET | Arista Networks, Inc. | Technology | 31% | 43% | 47% | 42% | 0.0x | core | very high growth: durability unproven |
| 3 | MA | Mastercard Incorporated | Financials | 16% | 58% | 52% | 51% | 1.1x | core |  |
| 4 | PLTR | Palantir Technologies Inc. | Technology | 33% | 32% | 47% | 32% | 0.0x | core | margin far above 5y-ago level (cyclical/peak risk); very high growth:  |
| 5 | MU | Micron Technology, Inc. | Semiconductors | 37% | 75% | 44% | 43% | 0.0x | core | margin far above 5y-ago level (cyclical/peak risk); very high growth:  |
| 6 | AVGO | Broadcom Inc. | Semiconductors | 22% | 40% | 42% | 30% | 2.5x | core | margin far above 5y-ago level (cyclical/peak risk); SBC >=10% of reven |
| 7 | FTNT | Fortinet, Inc. | Technology | 21% | 31% | 33% | 29% | 0.2x | core |  |
| 8 | BKNG | Booking Holdings Inc. | Consumer discretionary | 32% | 33% | 34% | 31% | 2.1x | core | margin far above 5y-ago level (cyclical/peak risk); very high growth:  |
| 9 | INTU | Intuit Inc. | Technology | 17% | 27% | 40% | 31% | 0.9x | core |  |
| 10 | ADBE | Adobe Inc. | Technology | 13% | 37% | 41% | 33% | 0.6x | core |  |
| 11 | FICO | Fair Isaac Corp | Technology | 14% | 50% | 42% | 35% | 4.9x | core | debt/FCF >4x |
| 12 | ADI | Analog Devices, Inc. | Semiconductors | 16% | 39% | 36% | 34% | 1.8x | core | margin far above 5y-ago level (cyclical/peak risk) |
| 13 | CRM | Salesforce, Inc. | Technology | 14% | 20% | 35% | 26% | 1.0x | core | margin far above 5y-ago level (cyclical/peak risk) |
| 14 | RMD | Resmed Inc. | Healthcare | 12% | 33% | 29% | 27% | 0.2x | core |  |
| 15 | KLAC | Kla Corp | Semiconductors | 14% |  | 28% | 25% | 1.6x | core |  |
| 16 | V | Visa Inc. | Financials | 14% | 61% | 48% | 46% | 0.9x | core | FCF margin fell >8pts vs 5y ago |
| 17 | MSFT | Microsoft Corp | Technology | 15% | 47% | 20% | 16% | 0.6x | core | FCF margin fell >8pts vs 5y ago |
| 18 | SCHW | Schwab Charles Corp | Financials | 15% |  | 37% | 35% | 2.5x | core | FCF margin fell >8pts vs 5y ago |
| 19 | DXCM | Dexcom, Inc. | Healthcare | 19% | 20% | 23% | 20% | 0.0x | core |  |
| 20 | PAYX | Paychex, Inc. | Industrials | 10% | 40% | 37% | 35% | 2.0x | core |  |
| 21 | CPRT | Copart, Inc. | Industrials | 12% | 35% | 27% | 26% | 0.0x | core |  |
| 22 | EOG | Eog Resources, Inc. | Energy | 15% | 28% | 42% | 41% | 0.8x | core | margin far above 5y-ago level (cyclical/peak risk) |
| 23 | MNST | Monster Beverage Corp | Consumer staples | 13% | 29% | 24% | 22% | 0.2x | core |  |
| 24 | ISRG | Intuitive Surgical, Inc. | Healthcare | 18% | 29% | 25% | 17% |  | core |  |
| 25 | VRTX | Vertex Pharmaceuticals Inc / | Healthcare | 14% | 35% | 27% | 21% |  | core | FCF margin fell >8pts vs 5y ago |
| 26 | DECK | Deckers Outdoor Corp | Consumer discretionary | 17% | 23% | 20% | 19% |  | core |  |
| 27 | BX | Blackstone Inc. | Financials | 19% |  | 31% | 21% | 2.8x | core | SBC >=10% of revenue |
| 28 | MSCI | Msci Inc. | Financials | 13% | 55% | 49% | 46% | 4.0x | core | debt/FCF >4x |
| 29 | IDXX | Idexx Laboratories Inc /De | Healthcare | 10% | 32% | 25% | 23% | 0.4x | core |  |
| 30 | LRCX | Lam Research Corporation | Semiconductors | 10% | 35% | 21% | 19% | 0.8x | core |  |
| 31 | LLY | Eli Lilly And Company | Healthcare | 22% |  | 14% | 13% | 4.6x | overlay | debt/FCF >4x |
| 32 | REGN | Regeneron Pharmaceuticals, I | Healthcare | 11% | 25% | 28% | 22% | 0.5x | overlay |  |
| 33 | PGR | Progressive Corp/Oh/ | Financials | 16% |  | 20% | 19% | 0.4x | overlay |  |
| 34 | SPGI | S&P Global Inc. | Financials | 16% | 42% | 36% | 34% | 2.4x | overlay | FCF margin fell >8pts vs 5y ago |
| 35 | JPM | Jpmorgan Chase & Co | Financials | 9% |  |  |  |  | overlay |  |
| 36 | UNP | Union Pacific Corp | Industrials | 5% | 40% | 22% | 22% | 5.8x | overlay | debt/FCF >4x |
| 37 | COST | Costco Wholesale Corp /New | Consumer staples | 9% | 4% | 3% | 3% | 0.4x | overlay |  |
| 38 | KO | Coca Cola Co | Consumer staples | 8% | 29% | 11% | 10% | 7.1x | overlay |  |
| 39 | GOOGL | Alphabet Inc. | Technology | 16% | 32% | 18% | 12% | 0.7x | overlay |  |
| 40 | META | Meta Platforms, Inc. | Technology | 19% | 41% | 23% | 13% | 1.3x | overlay | SBC >=10% of revenue |

Metrics are measured from filings. "Flags" are mechanical warnings: *margin far above 5y-ago level* means the operating margin is 15 or more points above its level five years earlier, which can mean cyclical peak; *SBC >=10%* means stock compensation is 10% or more of revenue; *debt/FCF >4x* means leverage worth examining.

## 4. Sector concentration in the shortlist

Technology and semiconductors together are about 16 of 40 names, which is more than a diversified moderate-risk portfolio should hold. The final ranking in Phase 9 will be limited by sector caps and by correlation (AI-related names move together). Healthcare (8 names), financials (9), industrials (4), consumer (5) and energy (1) give diversification. Utilities, REITs, materials, telecom and renewables are absent: either parked, or they failed filters on growth, leverage or cash flow. That is a finding, not an oversight, but the parked group needs its own analysis before it is ruled out.

## 5. Missing and uncertain data

- **Revenue data failed for 8 companies:** BlackRock (BLK), Exxon (XOM), GE Vernova (GEV), AEP, Comcast (CMCSA), Ametek (AME), Vulcan Materials (VMC), Xcel (XEL). They are not rejected on merit and should be re-checked by hand. BLK and AME in particular could rank well.
- **Two requested tickers (Fiserv, Marsh McLennan)** were not found under their old symbols in the SEC ticker file and were not screened.
- **Category B (undervalued growth) cannot be identified without valuation.** The `B?` hint in the data marks companies whose margins and FCF are improving; it says nothing about whether they are cheap.
- **No share prices, market caps or forward estimates** were used anywhere.

## 6. What comes next

1. **Phase 7 (needs no prices):** build full financial histories (income statement, balance sheet, cash flow, ratios) from 10-Ks for about 20 of these 40, and read business and risk sections. Prior to that, I would drop the weakest-fit names and decide which overlay names stay.
2. **Phases 8–9 (needs prices and estimates):** valuation, reverse DCF, scoring, ranking. This is blocked until you provide a verified price and forward-estimate source, or paste in prices.

## 7. Files

- `research/data/screen_stage2_survivors.csv`: all 154 survivors with metrics and scores
- `research/data/screen_stage3_shortlist.csv`: the 40 shortlisted
- `research/data/screen_eliminations.csv`: everything rejected, parked or set aside, with reasons
