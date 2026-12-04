# Monte Carlo simulation

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Basket (top 3 ranked (no undervalued picks this week)): **IMH, EQTY, KCB**, equal weight, as of 2026-12-04.

Weekly basket returns from 2016-W51 to 2026-W49 (520 weeks) are resampled in 4-week blocks to keep short-term momentum and volatility clustering. Each path adds the basket's net dividend yield (4.9%) and one round trip of trading costs. Results are annualised.

- **History:** repeats the basket's own past drift and volatility.
- **Valuation-anchored:** keeps the historical volatility but centres the drift on the engine's base projection (6.9% a year).
- Net 364-day T-bill: 7.64%.

| Model | Horizon | P5 | P25 | Median | P75 | P95 | P(beat T-bill) | P(loss) |
|---|---|---|---|---|---|---|---|---|
| History | 1y | -22.0% | -0.4% | 17.7% | 38.4% | 77.0% | 64% | 26% |
| History | 3y | -5.7% | 8.1% | 19.2% | 31.2% | 51.5% | 76% | 11% |
| History | 5y | -0.5% | 10.9% | 19.5% | 29.5% | 44.4% | 82% | 5% |
| Valuation-anchored | 1y | -29.7% | -10.3% | 6.1% | 24.7% | 59.5% | 47% | 40% |
| Valuation-anchored | 3y | -15.0% | -2.6% | 7.3% | 18.2% | 36.5% | 49% | 31% |
| Valuation-anchored | 5y | -10.3% | -0.1% | 7.6% | 16.6% | 30.1% | 50% | 25% |

## Stress tests

| Window | Dates | Basket | Universe |
|---|---|---|---|
| 2016 rate cap shock | 2016-08-01 to 2016-12-31 | n/a | n/a |
| COVID crash | 2020-02-01 to 2020-04-30 | -18.7% | -16.2% |
| 2023 sell-off | 2023-01-01 to 2023-12-31 | -13.5% | -3.5% |

Worst historical stretches for this basket (split-adjusted prices, dividends excluded):

- 4 weeks starting 2020-W11: -22.3%
- 13 weeks starting 2020-W03: -30.3%
- 52 weeks starting 2020-W03: -27.1%

## Limitations

- The past is resampled, so regimes that never happened in the sample cannot appear.
- Stress returns add dividends net of withholding tax and use today's basket, not what the engine would have picked then.
- Dividends are assumed constant at the current net yield.
