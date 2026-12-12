# Monte Carlo simulation

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Basket (top 3 ranked (no undervalued picks this week)): **BAT, EQTY, KCB**, equal weight, as of 2026-12-12.

Weekly basket returns from 2016-W52 to 2026-W50 (520 weeks) are resampled in 4-week blocks to keep short-term momentum and volatility clustering. Each path adds the basket's net dividend yield (7.9%) and one round trip of trading costs. Results are annualised.

- **History:** repeats the basket's own past drift and volatility.
- **Valuation-anchored:** keeps the historical volatility but centres the drift on the engine's base projection (9.2% a year).
- Net 364-day T-bill: 7.64%.

| Model | Horizon | P5 | P25 | Median | P75 | P95 | P(beat T-bill) | P(loss) |
|---|---|---|---|---|---|---|---|---|
| History | 1y | -20.9% | -1.4% | 14.4% | 33.0% | 62.5% | 60% | 27% |
| History | 3y | -7.3% | 5.7% | 15.5% | 25.8% | 42.9% | 70% | 13% |
| History | 5y | -2.2% | 8.3% | 16.0% | 24.2% | 37.4% | 76% | 8% |
| Valuation-anchored | 1y | -25.1% | -6.5% | 8.4% | 26.0% | 54.0% | 51% | 36% |
| Valuation-anchored | 3y | -12.2% | 0.2% | 9.5% | 19.2% | 35.4% | 55% | 25% |
| Valuation-anchored | 5y | -7.4% | 2.6% | 9.9% | 17.7% | 30.2% | 58% | 19% |

## Stress tests

| Window | Dates | Basket | Universe |
|---|---|---|---|
| 2016 rate cap shock | 2016-08-01 to 2016-12-31 | n/a | n/a |
| COVID crash | 2020-02-01 to 2020-04-30 | -28.0% | -16.2% |
| 2023 sell-off | 2023-01-01 to 2023-12-31 | -18.5% | -3.5% |

Worst historical stretches for this basket (split-adjusted prices, dividends excluded):

- 4 weeks starting 2020-W11: -28.6%
- 13 weeks starting 2020-W03: -35.2%
- 52 weeks starting 2019-W45: -30.8%

## Limitations

- The past is resampled, so regimes that never happened in the sample cannot appear.
- Stress returns add dividends net of withholding tax and use today's basket, not what the engine would have picked then.
- Dividends are assumed constant at the current net yield.
