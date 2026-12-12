# Phase 3–4: Sector Research and Industry Prioritisation

**Research date:** 2026-12-12  |  **Macro context:** `01-macro-market-report.md`
**Status:** Provisional. Fundamentals are from SEC EDGAR XBRL filings (primary). Sector structure, drivers and risks are my own analysis from general knowledge and are not sourced to filings. **Sector valuation levels (P/E, EV/EBITDA) were not retrieved**, because no verified price or estimate source is reachable. Where I comment on valuation it is flagged as an assumption to verify, not a finding.
**Not personalised financial advice.** Industries are ranked for *research priority*, not as buy recommendations.

## 1. How to read this

- **Evidence base:** about 120 large US-listed companies across the 24 requested sectors, with up to six fiscal years each (latest fiscal years end between Nov 2025 and Oct 2026). Table: `research/data/sector_fundamentals.csv`. These are *representative leaders*, not the full 200-company screen, which is Phase 5.
- **FCF** here is operating cash flow minus capex. **SBC-adjusted FCF** subtracts stock-based compensation as a share of revenue, because SBC is a real cost to shareholders.
- **Data limits:** diluted EPS growth and share-count change are unreliable where stock splits were not restated (for example NVDA, AVGO, NOW, LRCX, KLAC, WMT, TSLA) or where a loss year sets the base (BKNG, TJX, WFC). I did not use them for conclusions. Banks, insurers and REITs have no meaningful FCF in this method. AMT, DLR and XOM have tag problems and are excluded from ratios. Ratios are not comparable across financial and non-financial firms.
- **Evidence strength:** revenue CAGR, margins and FCF are measured. Moat, competitive structure and regulatory comments are judgement.

## 2. Cross-sector findings from the data

1. **The AI buildout is consuming cash at the biggest platforms.** FCF margin, latest fiscal year versus five years earlier: Microsoft 20.2% vs 33.4%, Meta 22.9% vs 27.4%, Alphabet 18.2% vs 19.1%, Amazon 1.1% vs 6.7%. Oracle's FCF margin is -35.2% and it carries about $130bn of debt. Revenue is growing (10–18% CAGR), but the buildout turns earnings into capex. The question for this cycle is whether the return on that spending arrives.
2. **The suppliers capture the cash first.** Nvidia (60% operating margin, 45% FCF margin, 67% revenue CAGR), Broadcom (40% op margin, 42% FCF margin), Micron (75% operating margin, 44% FCF margin, 37% revenue CAGR) and Arista (43% op margin, 47% FCF margin). These are very high margins in an industry with a history of cycles; Micron's margin in particular looks like a peak-cycle number. Quality is clear; the durability of these margins is the open question.
3. **Software "FCF" overstates cash for several names.** After SBC: CrowdStrike 4.4% (headline 27.2%), Zscaler 0.9% (25.4%), ServiceNow 19.7% (34.5%), Palo Alto 20.4% (35.8%). Adobe (33.3%), Intuit (30.8%), Fortinet (28.6%) and Salesforce (26.2%) hold up much better.
4. **Payments, ratings and exchanges are the highest-quality profit pools in the sample.** Visa 61% operating margin and 48% FCF margin, Mastercard 58% and 52%, S&P Global 42% and 36%, Moody's 43% and 33%. Revenue CAGR 8–17%. Valuation is the likely issue (assumption, not verified).
5. **Healthcare shows both quality and breakdown.** Intuitive Surgical (18% revenue CAGR, 29% op margin), Vertex (14%, 35%), Lilly (22% revenue CAGR) and Regeneron are strong. UnitedHealth has a 4.2% operating margin and falling EPS (-3.8% CAGR); that is a thesis-deterioration flag, not a bargain by default. Pfizer, BMY and Johnson & Johnson show 2–9% revenue CAGR with heavy patent-cliff exposure.
6. **Defensives are real but slow.** Staples: revenue CAGR 3–9%, FCF margins 2–26%. Costco and Walmart have 3–4% margins on very large revenue. Procter & Gamble grew revenue at 2.7% a year.
7. **Capital-heavy regulated sectors burn cash.** Duke and Southern have negative FCF margins in 5 of 6 years (-5% and -10% latest) and carry $55–87bn of debt. Equinix FCF is -4.3%. These are funded by debt and equity issuance, which gets more expensive with a 4.93% 10-year yield.
8. **Industrial and defense profits are steady rather than spectacular.** Primes (Lockheed, Northrop, General Dynamics, RTX) earn 10–11% operating margins and 7–10% FCF margins, with revenue CAGR of 3–8%. Caterpillar, Eaton, GE and Union Pacific do better on returns.
9. **Intel and UnitedHealth are the sample's clearest cautionary tales** (negative or collapsing margins and cash flow in the data). Low multiples would not make them safe.

## 3. Sector-by-sector (all 24 requested)

Rating key (research priority for Phases 5–9): **A** = prioritise, **B** = selective, **C** = low priority or special-situation only. Each is a *screening* priority, based on growth, profitability, cash quality and 5–10-year drivers, with valuation unverified.

### Technology

**1. Information technology (large software and platforms: MSFT, ORCL, ADBE, CRM, NOW, INTU, AAPL, IBM, ACN)** — **B+**
- *Data:* Revenue CAGR 4–24%. Operating margins 14–47% (Microsoft 47%). FCF margin 16–41% outside Oracle. SBC 3–15% of revenue.
- *Structure:* Dominant platforms with high switching costs and recurring revenue. Microsoft and Adobe have the best cash conversion; Oracle has a balance-sheet question.
- *Drivers:* AI monetisation, cloud migration, enterprise automation.
- *Risks:* AI disrupting seat-based software; capex squeezing FCF; regulatory scrutiny; valuations (unverified).
- *Take:* Strong businesses. Be selective on price and on SBC.

**2. Semiconductors (NVDA, AVGO, AMD, TXN, QCOM, MU, AMAT, LRCX, KLAC, INTC, ADI)** — **B**
- *Data:* Revenue CAGR from -7.5% (Intel) to 67% (Nvidia). Operating margins 11–75% (Intel -4%). FCF margins 15–45% except Intel.
- *Structure:* Concentrated, capital-intensive, cyclical. Leaders have real moats (CUDA ecosystem, process technology, equipment know-how).
- *Drivers:* AI accelerators, memory, advanced packaging, equipment. Analog (TXN, ADI) is a slower recovery.
- *Risks:* Peak-cycle margins, customer concentration (a handful of hyperscalers), export controls and Taiwan exposure, overcapacity.
- *Take:* Excellent economics today, high cyclical risk. Moderate-risk investors should size carefully and favour diversified names (Broadcom, ADI, equipment).

**3. Artificial intelligence (cross-sector theme; platforms and infrastructure: MSFT, GOOGL, AMZN, META, NVDA, AVGO, ANET, VRT)** — **B**
- *Data:* See cross-sector finding 1. Capex is compressing platform FCF.
- *Judgement:* The value so far has flowed to suppliers. The question is whether platform returns on this spending justify it. Distinguish real revenue (cloud, advertising, enterprise) from marketing.

**4. Cloud computing (AMZN, MSFT, GOOGL, ORCL; networking ANET, CSCO)** — **B**
- *Data:* Strong revenue growth, falling FCF margins as capex rises.
- *Structure:* Three-way oligopoly with scale advantages. Oracle is a smaller, leveraged challenger.

**5. Cybersecurity (CRWD, PANW, FTNT, ZS)** — **B**
- *Data:* Revenue CAGR 21–41%. Fortinet profitable (31% op margin, 29% SBC-adjusted FCF). CrowdStrike and Zscaler have 4% and 1% SBC-adjusted FCF margins and operating losses.
- *Structure:* Consolidating platforms; recurring revenue; durable demand.
- *Risks:* Stretched valuations (unverified), SBC dilution, competition from Microsoft.
- *Take:* Great end-market, uneven quality of earnings. Fortinet and Palo Alto screen best on the data.

**6. Software** — see item 1; **B+**

**7. Data centers and digital infrastructure (EQIX, DLR, AMT; VRT)** — **B-**
- *Data:* Equinix revenue CAGR 9%, operating margin 20%, FCF negative. Digital Realty revenue CAGR 9%. Vertiv revenue CAGR 18.5%, op margin 18%, FCF margin 18%. (AMT data not usable.)
- *Judgement:* Equinix and Digital Realty are capital-hungry and rate-sensitive. Suppliers of power and cooling (Vertiv) have better economics. Strong demand, but returns are tied to financing costs.

### Healthcare

**8. Healthcare (devices, services, tools: UNH, ABT, ISRG, TMO, DHR, SYK, MDT)** — **A-**
- *Data:* Revenue CAGR 2–18%. Operating margins 14–29% (UNH 4%). FCF margins 14–25%. SBC under 2% except Intuitive (7.8%).
- *Structure:* Ageing demographics, procedure growth. Intuitive, Stryker and Abbott have durable moats. Managed care (UNH) is under margin and regulatory pressure.
- *Risks:* Reimbursement policy, medical-cost inflation, drug pricing, tools sector demand (TMO, DHR have only 2–7% CAGR).

**9. Biotechnology (VRTX, REGN, GILD, AMGN)** — **B+**
- *Data:* Vertex 14% revenue CAGR, 35% op margin; Regeneron 11%, 25%. Amgen and Gilead slower (4–8%).
- *Risks:* Binary clinical outcomes, patent expiries, pricing policy. Platform franchises (Vertex) are lower risk than single-asset companies.

**10. Pharmaceuticals (LLY, JNJ, MRK, ABBV, PFE, BMY)** — **B+**
- *Data:* Lilly revenue CAGR 22%. Merck 9%, AbbVie 6%, Pfizer 8.5%, J&J 2.7%, BMY 2.5%. FCF margins 14–29%. Net debt is meaningful at Pfizer, AbbVie, BMY.
- *Risks:* Patent cliffs, drug-price legislation, pipeline failure. Lilly's economics are exceptional, so its price will matter most (unverified).

### Financials

**11. Financial services — payments and ratings (V, MA, PYPL, SPGI, MCO, BLK)** — **A**
- See cross-sector finding 4. PayPal is the weaker one (9% CAGR, 18% operating margin).
- *Risks:* Regulation of card fees, stablecoin and account-to-account competition, valuation (unverified).

**12. Banking (JPM, BAC, WFC, C, GS, MS)** — **B**
- *Data:* Revenue CAGR 2–9% (JPM 8.8%). Net margin 17–31%. Net income margin and growth are reasonable; **FCF is not meaningful** for banks.
- *Judgement:* Value depends on credit quality, book value and return on tangible equity, which I have not yet analysed. Wider credit spreads and a flattening curve are cautionary. JPM is the quality benchmark.

**13. Insurance (BRK-B, PGR, CB, TRV, AIG)** — **B+**
- *Data:* Progressive revenue CAGR 15.5%; Chubb 10.5%; Travelers 8.8%. Underwriting discipline matters more than the aggregates here.
- *Risks:* Catastrophe losses, reserve adequacy, soft pricing cycles. Research needs combined ratios, not in this dataset.

### Consumer

**14. Consumer discretionary (TSLA, HD, LOW, MCD, NKE, SBUX, BKNG, TJX)** — **B**
- *Data:* Booking revenue CAGR 32% (post-Covid base effect), TJX 13%, McDonald's 7%, Home Depot 4.5%, Lowe's -0.7%, Nike 0.8%. Tesla operating margin 4.6%, FCF margin 6.6%.
- *Headwinds:* Mortgage rate at 7.23% and falling permits hurt home improvement. Wages are lagging inflation (see macro report).
- *Take:* McDonald's, TJX and Booking are the quality compounders here; Nike is a restructuring story (not yet evidence of recovery). Tesla is a valuation and execution question, not a quality-compounder profile.

**15. Consumer staples (PG, KO, PEP, COST, WMT, PM, MDLZ, CL)** — **B+**
- *Data:* Revenue CAGR 2.7–9%. Operating margins 4–37%. FCF margins 2–26%. Costco +9.1% a year, Philip Morris +7.2%, Coca-Cola +7.7%.
- *Take:* Defensive ballast for a moderate-risk plan. Growth is modest, so entry price drives returns. Verify valuation before committing.

### Industrials

**16. Industrials (CAT, DE, HON, GE, UNP, UPS, ETN, EMR, ROK, WM)** — **B+**
- *Data:* Revenue CAGR 1–10%. Operating margins 9–40%. FCF margins 5–22% (UPS 5%, Union Pacific 22%).
- *Take:* Eaton and Caterpillar have exposure to electrification and data-centre buildouts. Union Pacific and Waste Management are quality compounders with pricing power. UPS is a low-return, low-growth profile.

**17. Aerospace and defense (LMT, RTX, NOC, GD, LHX, HWM)** — **B**
- *Data:* Revenue CAGR 2.7–11%. Operating margins 9–11% (Howmet 25%). FCF margins 7–10% (Howmet 17%).
- *Judgement:* Defense budgets are supportive, but primes are fixed-price-contract businesses with low margins and execution risk. Aerospace suppliers (Howmet) have better economics but also higher valuations (unverified).

### Energy and Utilities

**18. Energy (XOM, CVX, COP, EOG, SLB, WMB, KMI)** — **B**
- *Data:* EOG has 28% operating margin and 42% FCF margin. Midstream (Williams, Kinder Morgan) 28–31% operating margin, FCF 7–19%. Exxon data not retrieved. Oil price not retrieved.
- *Risks:* Commodity price cycle (a "value" screen at peak earnings is a trap). Judge on through-the-cycle FCF.

**19. Renewable energy (NEE, ENPH, FSLR)** — **C+**
- *Data:* First Solar FCF positive in only 1 of 6 years; Enphase SBC is 14.5% of revenue; NextEra's debt is $90bn.
- *Risks:* Policy and subsidy dependence, interest-rate sensitivity, price competition from Chinese manufacturers.

**20. Nuclear energy and power producers (CEG, VST, BWXT, GEV)** — **B**
- *Data:* Revenue CAGR 7–10%. Operating margins 4–14%. FCF margins 6–10%. Constellation positive FCF in 1 of 5 years.
- *Judgement:* The investment case is the demand surge from data centres and electrification. The *data* does not show it yet, since margins are modest and FCF history is patchy. Expect the market to price in the story ahead of the numbers (unverified).

**21. Utilities (DUK, SO, AEP, D, NEE)** — **C+**
- *Data:* Revenue CAGR 4–8%. Negative FCF margins at Duke and Southern. Debt $46–87bn each.
- *Judgement:* Regulated returns can be steady, but with high rates, heavy capex needs and negative FCF, there is little margin of safety. Selective only.

### Materials, Real Estate, Telecom

**22. Materials and mining (LIN, SHW, FCX, NEM, NUE, APD)** — **B-**
- *Data:* Linde has 26% operating margin, 4.5% revenue CAGR, 15% FCF margin (a quality industrial gas franchise). Freeport and Newmont have cyclical commodity earnings (Newmont FCF margin 32%). Nucor FCF margin is -0.6%.
- *Take:* Linde and Sherwin-Williams are the quality names; miners are commodity bets.

**23. Real estate and REITs (PLD, O, PSA, WELL, EQIX, DLR, AMT)** — **C+**
- *Data:* FCF not meaningful in this method (FFO needed). Revenue growth is high at Realty Income and Welltower, but share counts rose 160% and 59% over five years, which means heavy dilution.
- *Headwinds:* 4.93% 10-year yield and a 7.2% mortgage rate. Research needs FFO and AFFO, not in this dataset.

**24. Telecommunications (T, VZ, TMUS, CMCSA, CHTR)** — **C+**
- *Data:* Revenue CAGR -2.6% to 5.2% (T-Mobile best). Debt $86–135bn at AT&T, Verizon, T-Mobile, Charter.
- *Take:* Cash-generative but low growth and high leverage. T-Mobile is the growth outlier. Low priority unless valuation is exceptional (unverified).

## 4. Phase 4: industries with the best 5–10-year prospects (provisional ranking)

Ranked on measured fundamentals plus my judgement of structural drivers. Valuation not yet applied.

| Rank | Industry | Why it ranks here | Main caution |
|---|---|---|---|
| 1 | **Payments, ratings and financial infrastructure** | Highest margins and cash conversion in the sample; durable moats; 8–17% growth | Valuation likely full (unverified); regulation |
| 2 | **Healthcare: devices, diagnostics, platform pharma/biotech** | Demographic growth, strong margins, defensive in a rate shock | Pricing policy, patent cliffs, UNH-style margin shocks |
| 3 | **AI and semiconductor supply chain** (select names) | Highest growth and cash flow in the market today | Cycle peak, customer concentration, geopolitics |
| 4 | **Electrification and power equipment** (ETN, VRT, GEV, CAT) | Demand from data centres and grid; real order books | Theme popularity; thin FCF history at some names |
| 5 | **Enterprise software with real FCF** (MSFT, ADBE, INTU, FTNT, CRM) | Recurring revenue, 26–33% SBC-adjusted FCF margins at the best | AI disruption of seat-based pricing; SBC |
| 6 | **Industrial compounders** (UNP, WM, CAT, ETN) | Pricing power, steady growth | Cyclical downturn |
| 7 | **Consumer staples and quality retail** (COST, KO, PG, TJX, MCD) | Defensive ballast, steady cash | Low growth, so entry price matters |
| 8 | **Insurance** (PGR, CB, BRK-B) | Compounding float and underwriting | Catastrophe and pricing cycles |
| 9 | **Energy (midstream and low-cost producers)** | Cash returns | Commodity cycle |
| 10 | **Utilities, REITs, telecom, renewables** | Yield and defensive characteristics | Negative FCF, leverage, rate sensitivity, policy risk |

**What this ranking is not:** it is not a prediction that these sectors will outperform. Many of the highest-quality sectors may already be priced for it. The ranking only decides where Phase 5 spends the most screening effort. Less fashionable areas (healthcare, staples, insurance, industrials) deserve a real look because moderate-risk investors benefit from avoiding valuation extremes.

## 5. Challenges to this analysis

- **Selection bias:** the sample is large, well-known leaders. Mid-caps and undervalued growth companies (Category B) will be covered in Phase 5.
- **Survivorship and recency:** five-year windows start in 2020–21, which flatters some growth and distorts others (travel, retail).
- **Fiscal-year mismatch:** latest fiscal years end between November 2025 and October 2026. Recent quarters are not included.
- **Valuation gap:** the biggest missing piece. A great sector at the wrong price is not a good investment.

## 6. Source notes

- **SEC EDGAR XBRL company facts** (`https://data.sec.gov/api/xbrl/companyfacts/`), annual 10-K data, retrieved 2026-12-12. Computed metrics are my calculations; they should be cross-checked against each company's 10-K before any decision.
- Sector structure and risk commentary is my own analysis, not drawn from a specific document.
