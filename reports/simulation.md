# Monte Carlo simulation

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Basket (top 3 ranked (no undervalued picks this week)): **EQTY, BAT, KCB**, equal weight, as of 2026-12-18.

Weekly basket returns from 2017-W01 to 2026-W51 (520 weeks) are resampled in 4-week blocks to keep short-term momentum and volatility clustering. Each path adds the basket's net dividend yield (8.0%) and one round trip of trading costs. Results are annualised.

- **History:** repeats the basket's own past drift and volatility.
- **Valuation-anchored:** keeps the historical volatility but centres the drift on the engine's base projection (10.1% a year).
- Net 364-day T-bill: 7.64%.

| Model | Horizon | P5 | P25 | Median | P75 | P95 | P(beat T-bill) | P(loss) |
|---|---|---|---|---|---|---|---|---|
| History | 1y | -22.3% | -1.5% | 14.0% | 32.0% | 63.5% | 61% | 27% |
| History | 3y | -7.4% | 5.7% | 15.8% | 26.5% | 43.6% | 71% | 14% |
| History | 5y | -2.2% | 8.2% | 15.9% | 24.0% | 37.4% | 76% | 8% |
| Valuation-anchored | 1y | -25.5% | -5.5% | 9.4% | 26.7% | 56.9% | 53% | 34% |
| Valuation-anchored | 3y | -11.2% | 1.5% | 11.1% | 21.3% | 37.8% | 60% | 21% |
| Valuation-anchored | 5y | -6.1% | 3.8% | 11.2% | 19.0% | 31.9% | 63% | 15% |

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
