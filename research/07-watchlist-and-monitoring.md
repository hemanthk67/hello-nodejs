# Phase 12: Watchlist, Monitoring Framework and Research Record

**Research date:** 2026-12-12  |  **Prices:** 2026-12-11 close  |  **Next review:** see section 4
Prices are from one source and should be re-verified before any trade. Accumulation levels are 80% of my base value and move whenever the valuation inputs change. They are research thresholds, not orders.

## 1. The four lists

### A. Buy candidates (high quality, attractive valuation on this model)

| Ticker | Price (12/11) | Accumulate ≤ | Expensive > | Price vs accumulation | Score | Valuation |
|---|---|---|---|---|---|---|
| NVDA | $128 | $135 | $202 | -5% | 85 | Cheap |
| INTU | $277 | $578 | $867 | -52% | 81 | Cheap |
| ADBE | $208 | $440 | $660 | -53% | 80 | Cheap |

All three come with a caution: NVDA carries high volatility and customer concentration; ADBE and INTU are priced for a decline in revenue that has not appeared in the filings (see section 8 of `05-valuation-and-ranking.md`). Size small, stage purchases, and keep each below 5–8% of the portfolio.

### B. Watchlist (good companies, currently too expensive or fair; need a lower price or more confirmation)

**Fair range (eligible for normal-sized monthly slices):**

| Ticker | Price (12/11) | Accumulate ≤ | Expensive > | Price vs accumulation | Score | Valuation |
|---|---|---|---|---|---|---|
| CPRT | $32.02 | $23.14 | $34.70 | +38% | 73 | Fair |
| RMD | $237 | $195 | $293 | +21% | 73 | Fair |
| PGR | $223 | $178 | $267 | +26% | 72 | Fair |
| JPM | $303 | $223 | $335 | +36% | 70 | Fair |
| SPGI | $460 | $314 | $470 | +47% | 69 | Fair |
| PAYX | $111 | $82.78 | $124 | +34% | 68 | Fair |

**Expensive (no new money until price falls toward the accumulation level):**

| Ticker | Price (12/11) | Accumulate ≤ | Expensive > | Price vs accumulation | Score | Valuation |
|---|---|---|---|---|---|---|
| MA | $661 | $365 | $547 | +81% | 77 | Expensive |
| AVGO | $351 | $161 | $242 | +117% | 75 | Expensive |
| MSFT | $440 | $212 | $317 | +108% | 74 | Expensive |
| FTNT | $173 | $108 | $162 | +60% | 74 | Expensive |
| ISRG | $403 | $191 | $286 | +111% | 73 | Expensive |
| V | $429 | $216 | $324 | +99% | 73 | Expensive |
| VRTX | $521 | $244 | $366 | +113% | 71 | Expensive |
| META | $687 | $398 | $598 | +72% | 71 | Expensive |
| GOOGL | $269 | $131 | $197 | +105% | 70 | Expensive |
| LLY | $1,375 | $557 | $836 | +147% | 68 | Expensive |

Names scoring below 65 (ADI, REGN, COST, KO, UNP) are low priority at current prices. Their businesses are real (Costco and Coca-Cola especially), but the price leaves little room: base-case expected returns are about 2.6–6.9% a year.

### C. Undervalued opportunities (improving fundamentals, valuation not yet assessed)

These passed the Stage 2 screen with improving margins or cash flow, but I have not valued them. They are the research queue for the next monthly review, in this order:

1. BKNG, BSX, IDXX, DXCM, HWM, FIX, STRL, CMG: margin and cash-flow improvement flagged by the screen (`research/data/screen_stage2_survivors.csv`, category hint `B?`).
2. KLAC, LRCX, ANET, MU, PLTR, FICO, MSCI, SCHW, BX, DECK, MNST, EOG: strong fundamentals with specific cautions (cycle, leverage, concentration); need valuation.
3. Eight companies where revenue data failed and must be checked by hand: BLK, XOM, GEV, AEP, CMCSA, AME, VMC, XEL.
4. The 14 parked utilities and REITs (FFO and regulatory analysis).
5. Genuine small and mid-cap candidates for a Category B sleeve: none have been screened beyond a handful of mid-cap compounders (ROL, BRO, EME, FIX, STRL, WSO, MORN, NVT, WTS, EXPO, SSD, CSL, TTEK, CROX), so this list is thin.

### D. Thesis deterioration (material negatives in the data)

| Ticker | Evidence | Status |
|---|---|---|
| UNH | Operating margin 4.2%, 3-year EPS decline, FCF margin below 5% | Avoid until evidence of recovery |
| INTC | Negative operating margin, FCF positive in only 2 of 6 years, revenue CAGR −7.5% | Avoid |
| NKE | Revenue CAGR 0.8%, EPS falling | Avoid until restructuring shows in margins |
| LOW | Revenue CAGR −0.7%; housing headwind | Avoid |
| REGN | Net income growth about 1% a year over 3 years; margin well off peak | Watch; do not add |
| UNP | Revenue growth 2% a year, falling over 3 years; payouts 122% of FCF | Watch; do not add |
| KO | Payouts 114% of FCF, funded by debt; low growth | Watch; do not add |
| PFE, BMY, T, CHTR | Low growth with leverage, patent cliff or both | Not researched further |

## 2. Per-holding review triggers (the "thesis invalidators" in short form)

A review is triggered, not an automatic sale, when any of these occur in a quarterly report or filing.

| Ticker | Review if |
|---|---|
| NVDA | Revenue growth falls below 20% y/y, operating margin below 45%, a top customer discloses in-house chip substitution, or export rules cut a large market |
| INTU / ADBE | Revenue growth turns negative; net subscription/customer additions fall; operating margin falls below 25% (INTU) or 30% (ADBE) |
| MA / V | A regulatory or legal ruling cuts fees materially; share of payments volume shifts to alternative rails |
| MSFT / GOOGL / META | FCF margin keeps falling while cloud/ad growth slows; capex guidance rises without revenue acceleration |
| AVGO | Loss of a major AI customer; VMware attrition; debt rising |
| RMD | Evidence that GLP-1 use is cutting new patient starts |
| CPRT | Volume declines for two quarters; auction fees fall |
| JPM / PGR | JPM: credit losses rising or ROTCE under 14%; PGR: combined ratio above 100 for two quarters |
| SPGI | Organic growth falls below 5%; goodwill impairment |
| All | Share count rising more than 3% a year; SBC above 15% of revenue; debt/FCF above 4x; auditor change, restatement or unexplained executive departures |

## 3. Macro alert thresholds (to avoid noise from routine moves)

Alert only if one of these occurs (monitor weekly):

- 10-year Treasury yield closes above 5.3%, or falls below 4.0%
- High-yield spread above 5.0% (now 3.76%)
- Sahm rule indicator reaches 0.5 (now −0.03)
- 10y–2y curve inverts (now +0.14)
- VIX above 35 for three consecutive days (now 26)
- S&P 500 down 20% from its peak (now −9.6%)
- Core PCE accelerates above 4% or the Fed signals more than 50bp of additional hikes

## 4. Review schedule

| Frequency | What I would do | Next due |
|---|---|---|
| **Weekly** | Macro dashboard (FRED series used in report 01), news and filings (8-Ks) on watchlist names, price vs accumulation levels. Alert only on threshold hits. | Week of 2026-12-14 |
| **Monthly** | Run the section 1 checklist in `06-...`; update prices; reassess accumulation levels; re-screen; decide the $1,000 allocation; work through list C. | Early Jan 2027 |
| **Quarterly** | Refresh fundamentals from 10-Q/10-K; rerun valuations and scores; revise theses; compare to guidance. | After January–February earnings; first full refresh March 2027 |
| **Annual** | Full portfolio review, sector allocation, risk and rebalancing, performance vs S&P 500 benchmark. | December 2027 |

I do not have a way to run these reviews on my own between sessions. If you want them automated, I can set up scheduled tasks in this session's environment (weekly and monthly runs). I have not created any; tell me if you want that.

## 5. Research record

**Completed (all committed in this branch):**

| # | Deliverable | File |
|---|---|---|
| 1–2 | Macro and market valuation | `01-macro-market-report.md` |
| 3–4 | Sector research and industry ranking | `02-sector-research.md` |
| 5–6 | Screening (276 companies) and 40-name shortlist | `03-screening-report.md` |
| 7 | Detailed fundamentals (24 companies) | `04-detailed-fundamentals.md` |
| 8–9 | Valuation, scoring, ranking | `05-valuation-and-ranking.md` |
| 10–11 | Portfolios and monthly plan | `06-portfolios-and-monthly-plan.md` |
| 12 | Watchlist and monitoring | this file |

**Unresolved and pending verification:**

1. Consensus forward earnings and growth estimates: not used. A paid or filed source would let me test my growth assumptions.
2. Visa share count (estimated at 1.92bn); verify from the 10-K cover page.
3. Insider ownership, insider transactions, executive compensation, governance (Forms 4 and proxy statements).
4. 10-K text: business descriptions, segment and customer concentration, risk factors, auditor notes.
5. JPM and PGR bank and insurer metrics (return on tangible equity, capital ratios, credit quality, combined ratio).
6. Historical valuation multiples (needs split-adjusted history) and peer comparison beyond this set.
7. Valuation of list C names; the eight failed-data names; utilities and REITs.
8. Russell 2000, market breadth, CAPE, forward S&P 500 earnings: only an ETF proxy and a secondhand forward P/E.
9. ETF expense ratios, yields and sector weights.
10. Price data is from one source (Yahoo Finance) and was cross-checked only against the S&P 500 level.

**Source dates:** FRED series through 2026-12-10/11; SEC XBRL filings through Oct 2026 fiscal periods (10-Qs filed through about Dec 2026); prices 2026-12-11.

**Data and scripts:** the intermediate data files are in `research/data/`. The scripts that produced them were run in a temporary scratch folder and are not saved in this repository; the method is described in each report.
