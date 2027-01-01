# Monte Carlo simulation

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Basket (top 3 ranked (no undervalued picks this week)): **EQTY, BAT, KPLC**, equal weight, as of 2027-01-01.

Weekly basket returns from 2017-W03 to 2026-W53 (520 weeks) are resampled in 4-week blocks to keep short-term momentum and volatility clustering. Each path adds the basket's net dividend yield (8.5%) and one round trip of trading costs. Results are annualised.

- **History:** repeats the basket's own past drift and volatility.
- **Valuation-anchored:** keeps the historical volatility but centres the drift on the engine's base projection (13.9% a year).
- Net 364-day T-bill: 7.64%.

| Model | Horizon | P5 | P25 | Median | P75 | P95 | P(beat T-bill) | P(loss) |
|---|---|---|---|---|---|---|---|---|
| History | 1y | -22.0% | -1.9% | 15.8% | 35.0% | 69.4% | 62% | 27% |
| History | 3y | -6.5% | 7.2% | 17.6% | 28.9% | 48.5% | 74% | 12% |
| History | 5y | -0.9% | 10.2% | 18.6% | 27.4% | 41.0% | 81% | 6% |
| Valuation-anchored | 1y | -24.3% | -4.8% | 12.4% | 31.1% | 64.4% | 57% | 31% |
| Valuation-anchored | 3y | -9.3% | 4.1% | 14.1% | 25.1% | 44.1% | 66% | 17% |
| Valuation-anchored | 5y | -3.8% | 6.9% | 15.1% | 23.6% | 36.8% | 73% | 10% |

## Stress tests

| Window | Dates | Basket | Universe |
|---|---|---|---|
| 2016 rate cap shock | 2016-08-01 to 2016-12-31 | n/a | n/a |
| COVID crash | 2020-02-01 to 2020-04-30 | -29.2% | -16.2% |
| 2023 sell-off | 2023-01-01 to 2023-12-31 | -8.2% | -3.5% |

Worst historical stretches for this basket (split-adjusted prices, dividends excluded):

- 4 weeks starting 2020-W10: -25.6%
- 13 weeks starting 2020-W02: -34.6%
- 52 weeks starting 2017-W51: -39.6%

## Limitations

- The past is resampled, so regimes that never happened in the sample cannot appear.
- Stress returns add dividends net of withholding tax and use today's basket, not what the engine would have picked then.
- Dividends are assumed constant at the current net yield.
