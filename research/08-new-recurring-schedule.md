# New recurring-investment schedule

**Date:** 2026-12-12  |  **Prices:** 2026-12-11 close  |  **Based on:** `05-valuation-and-ranking.md`, `06-portfolios-and-monthly-plan.md`
**This is a research plan, not personal financial advice.** I could not change anything in Robinhood. The recurring settings are not available through the connector, and the one account I can act in is the empty "MCP" account. You make these changes in the app.

## 1. What you have now (from your order history)

- **Daily** market buys of **$20 SPY + $20 VTI** ($40 a day, about $840 a month), running since 2026-07-06 ($10 + $10 until 2026-08-06).
- About $3,580 invested through the schedule so far. 100% in two overlapping broad-market ETFs.

## 2. The new schedule (monthly amount: $1,000)

If you invest less than $1,000, keep the same proportions (the last-but-one column shows $840, your current pace).

| Order | Monthly $ | Per week $ | Per month if $840 total | Rule today |
|---|---|---|---|---|
| VTI | $450 | $104 | $378 | Core. Always on. |
| INTU | $60 | $14 | $50 | Cheap: accumulate ≤ $578, pause above $867 (price $277). Cheap on model; capped at one slice (disruption risk) |
| ADBE | $60 | $14 | $50 | Cheap: accumulate ≤ $440, pause above $660 (price $208). Cheap on model; capped at one slice (disruption risk) |
| RMD | $60 | $14 | $50 | Fair: accumulate ≤ $195, pause above $293 (price $237).  |
| CPRT | $50 | $12 | $42 | Fair: accumulate ≤ $23.14, pause above $34.70 (price $32.02).  |
| JPM | $50 | $12 | $42 | Fair: accumulate ≤ $223, pause above $335 (price $303).  |
| PGR | $50 | $12 | $42 | Fair: accumulate ≤ $178, pause above $267 (price $223).  |
| SPGI | $40 | $9 | $34 | Fair: accumulate ≤ $314, pause above $470 (price $460).  |
| PAYX | $40 | $9 | $34 | Fair: accumulate ≤ $82.78, pause above $124 (price $111).  |
| NVDA | $0 | $0 | $0 | Paused: 6.4% of your account vs the 5% cap. Resume at $25/month when under 5% and price ≤ $135. |
| Cash sleeve | $140 | $32 | $118 | Not invested. Keep in the account or a T-bill/money-market fund. |

**Totals:** invested $860/month in 9 orders; $140/month held as cash.

### How to set it up in Robinhood
1. **Cancel the two daily rules** (SPY and VTI) in Recurring investments. Do not sell the SPY you hold.
2. **Create one recurring buy per line above.** Choose monthly, the first trading day, or weekly with the "per week" amounts: it makes little difference over time. Fewer, larger orders are easier to manage. Fractional shares must be enabled for the small amounts.
3. **Make sure funding covers it.** Your cash is under $1, so each buy depends on a deposit arriving first. A failed order only means a missed buy, but check the first month.

## 3. Rules that keep the schedule honest (review monthly, 10 minutes)

1. **Price rule:** if a stock's price is above its "pause above" level, pause that buy and send the money to VTI. If it is at or below "accumulate", you may buy up to one extra slice, but INTU and ADBE are capped at one slice because the market may be right about AI disruption.
2. **Position cap:** no single stock above 8% of the account (NVDA 5%). At current sizes each new stock reaches about 3–4% after 12 months.
3. **Thesis check:** pause any stock that shows a review trigger in `07-watchlist-and-monitoring.md` (for example JPM credit losses rising, or ADBE/INTU revenue turning negative).
4. **Cash rule:** if cash exceeds 15% of the portfolio, send the excess to VTI.
5. **NVDA:** resume at $25/month once it is below 5% of the account (at today's prices that is about when the account passes $6,200) and the price is at or below $135.
6. **RDW:** no new buys. It is speculative and I haven't researched it.
7. **Do not sell for ordinary volatility.** Review only on a thesis break or an annual rebalance.

## 4. What this changes

| | Now | New |
|---|---|---|
| Broad ETF share of new money | 100% (two overlapping funds) | 45% (VTI only) |
| Individual stocks | 0% | 41% (8 names, $40–60 each) |
| Cash held back | 0% | 14% |
| Number of recurring rules | 2 (daily) | 9 (monthly or weekly) |
| Technology exposure of new money | about 30% (index weight, unverified) | about 25% (VTI 13.5% + INTU/ADBE 12%) |

Over 12 months the plan buys about $5,400 of VTI, about $720 each of INTU, ADBE and RMD, $600 each of CPRT, JPM and PGR, and $480 each of SPGI and PAYX, with $1,680 left in cash.

## 5. Check-ups

- **Monthly:** run the rules in section 3.
- **Quarterly:** after each earnings season, refresh valuations (re-run `05`), then update the "pause above" and "accumulate" prices.
- **Annually (December 2027):** review the whole account, rebalance and reset the amounts.

## 6. Caveats

- The "cheap" and "fair" labels come from my model and depend on assumptions I chose. They may be wrong, and I haven't used analyst estimates.
- Fund fees, yields and sector weights were not verified.
- This plan ignores your taxes, other accounts, and anything that gives you a reason to prefer fewer holdings. A single total-market ETF is a perfectly sound answer if you don't want to follow individual stocks.
