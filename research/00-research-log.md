# Research log

| Phase | Status | Date | Output |
|---|---|---|---|
| 1. Economic and market environment | Done, provisional | 2026-12-12 | research/01-macro-market-report.md |
| 2. Index levels and market valuation | Done, valuation provisional | 2026-12-12 | same file, sections 3–4 |
| 3. Sector research | Done, valuation not applied | 2026-12-12 | research/02-sector-research.md, research/data/sector_fundamentals.csv |
| 4. Attractive 5–10-year industries | Done, provisional ranking | 2026-12-12 | same file, section 4 |
| 5. Screen 200+ companies | Done (276 screened, 154 survive) | 2026-12-12 | research/03-screening-report.md |
| 6. Narrow to 30–40 | Done (40) | 2026-12-12 | same file, section 3 |
| 7. Detailed fundamentals (15–25) | Done (24 analysed; 20 advance, 4 watchlist) | 2026-12-12 | research/04-detailed-fundamentals.md |
| 8–9. Valuation, scoring, ranking | Done (24 valued; model assumptions mine, no consensus estimates) | 2026-12-12 | research/05-valuation-and-ranking.md |
| 10–11. Portfolios and monthly plan | Done | 2026-12-12 | research/06-portfolios-and-monthly-plan.md |
| 12. Watchlist and monitoring | Done | 2026-12-12 | research/07-watchlist-and-monitoring.md |
| 10–12. Portfolios, monthly plan, watchlist | Not started | | |

## Pending verification
- S&P 500 forward P/E and forward EPS: only a secondhand figure (FactSet via search summary). Need the original or company-level data.
- Russell 2000 level and returns: not available from FRED this session.
- Market breadth, Shiller CAPE, market cap to GDP, index dividend yield: not retrieved.
- Jobless claims, JOLTS, oil, ISM/PMI: not retrieved.
- Individual share prices and fundamentals for Phases 5+: SEC EDGAR is reachable; a verified price source is still needed.

- Sector valuation multiples: not retrieved at sector level; stock-level valuation done in report 05 with Yahoo prices.
- Sector sample is about 120 leaders, not the 200+ screen. Mid-caps and Category B names come in Phase 5.
- Computed fundamentals (SEC XBRL) should be cross-checked against 10-Ks for finalists. EPS growth and share counts are unreliable where splits were not restated.
- Missing or broken data: XOM revenue, AMT and DLR ratios, bank and insurer FCF, REIT FFO.

- Eight companies with failed revenue data need manual check: BLK, XOM, GEV, AEP, CMCSA, AME, VMC, XEL.
- Utilities/REITs parked, not analysed.

- Phase 7 pending: insider ownership/transactions, executive pay, governance, 10-K text and risk factors, bank/insurer metrics for JPM and PGR, auditor and restatement checks.

## Network access
Reachable: fred.stlouisfed.org, data.sec.gov, www.sec.gov, www.federalreserve.gov. Allowed but untested: home.treasury.gov, www.bls.gov, www.bea.gov. Also allowed and working: query1.finance.yahoo.com (prices). Blocked or unusable: stooq.com (JavaScript challenge), FactSet.
