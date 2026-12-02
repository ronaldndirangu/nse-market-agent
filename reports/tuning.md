# Weight tuning

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Generated 2026-12-02. Prices through 2026-11-30. 118 reconstructed month starts (first 2017-03-01), 286 candidate weightings.

**Keep the current weights. The tuner would pick margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1 on all matured data, but the evidence does not clear the review gate: at every evaluated horizon, walk-forward selection must have at least 24 out-of-sample windows, beat the current weights' mean rank IC by at least 0.02, win on IC in more than 50% of windows, and earn a higher top-5 excess return.**

Current weights: dividend yield 0.3, margin of safety 0.1, momentum 0.4, quality 0.2. Selected on all matured data: margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1.

## Method

Candidates split a weight of 1 across margin of safety, quality, momentum, dividend yield in steps of 0.1, plus the current weights. On each month start, the tuner picks the candidate with the best mean 3-month rank IC over windows that had fully ended by that date (at least 6), then ranks that month's stored point-in-time z-scores with it. Ties go to the candidate closest to the current weights. Every result below is out of sample: the weights were chosen before the window started.

The weights change only through a reviewed pull request, and the tuner proposes one only when it clears this gate: at every evaluated horizon, walk-forward selection must have at least 24 out-of-sample windows, beat the current weights' mean rank IC by at least 0.02, win on IC in more than 50% of windows, and earn a higher top-5 excess return. Overlapping monthly windows are not independent, so the gate asks for a clear, consistent gain before a change is worth reviewing.

## Out-of-sample results

| Horizon | Weights | Windows | Top 5 | Universe (EW) | Excess | Hit rate | Rank IC | Windows won on IC |
|---|---|---|---|---|---|---|---|---|
| 3m | current weights | 106 | 6.4% | 4.5% | 2.0% | 53% | +0.186 |  |
| 3m | walk-forward | 106 | 6.3% | 4.5% | 1.9% | 52% | +0.159 | 43% |
| 12m | current weights | 97 | 24.5% | 20.2% | 4.3% | 59% | +0.258 |  |
| 12m | walk-forward | 97 | 24.5% | 20.2% | 4.3% | 59% | +0.255 | 51% |

## Weights chosen over time

| From | Training windows | Weights |
|---|---|---|
| 2017-11-01 | 6 | margin of safety 0.1, quality 0.2, momentum 0.4, dividend yield 0.3 |
| 2018-02-01 | 9 | margin of safety 0.1, quality 0.3, momentum 0.4, dividend yield 0.2 |
| 2018-03-01 | 10 | quality 0.5, momentum 0.4, dividend yield 0.1 |
| 2018-10-01 | 17 | quality 0.4, momentum 0.5, dividend yield 0.1 |
| 2018-11-01 | 18 | margin of safety 0.1, quality 0.5, dividend yield 0.4 |
| 2018-12-01 | 19 | quality 0.5, momentum 0.1, dividend yield 0.4 |
| 2019-01-01 | 20 | quality 0.2, momentum 0.4, dividend yield 0.4 |
| 2021-10-01 | 53 | quality 0.4, momentum 0.5, dividend yield 0.1 |
| 2022-05-01 | 60 | quality 0.6, dividend yield 0.4 |
| 2022-07-01 | 62 | quality 0.4, momentum 0.5, dividend yield 0.1 |
| 2022-10-01 | 65 | margin of safety 0.1, quality 0.5, dividend yield 0.4 |
| 2022-11-01 | 66 | quality 0.4, momentum 0.5, dividend yield 0.1 |
| 2023-06-01 | 73 | margin of safety 0.1, quality 0.3, momentum 0.5, dividend yield 0.1 |
| 2024-04-01 | 83 | margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1 |
| 2024-12-01 | 91 | margin of safety 0.1, quality 0.3, momentum 0.5, dividend yield 0.1 |
| 2025-01-01 | 92 | margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1 |
| 2025-06-01 | 97 | quality 0.3, momentum 0.5, dividend yield 0.2 |
| 2025-07-01 | 98 | margin of safety 0.1, quality 0.3, momentum 0.4, dividend yield 0.2 |
| 2025-09-01 | 100 | margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1 |
| 2026-06-01 | 109 | margin of safety 0.2, quality 0.3, momentum 0.2, dividend yield 0.3 |
| 2026-08-01 | 111 | margin of safety 0.2, quality 0.3, momentum 0.4, dividend yield 0.1 |

## Limitations

- Monthly windows overlap at the 3 and 12-month horizons, so they are not independent observations.
- Point-in-time fundamentals are short until the backfill PRs are merged, so the sample is small and covers one market regime. Rerun after merging them.
- Stored z-scores were computed with today's T-bill and cost of equity, so the margin of safety signal in early months is not what the engine would have seen then. Price signals are unaffected.
- The universe is 16 stocks; one month's IC is noisy.
