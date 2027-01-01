# Retrospective

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

Generated 2027-01-01. Prices through 2027-01-01. Reconstructed rankings cover 119 month starts (first 2017-03-01); the live ledger covers 30 days (first 2026-11-11).

## Forward scorecard

Each ranking date, the top 5 by composite score is held for 1, 3, 6 and 12 months and compared with the equal-weight universe and NASI on total return. Hit rate is the share of top-5 picks that beat the equal-weight universe. Rank IC is the Spearman correlation between composite score and forward return across all ranked stocks. Inside bear-bull is the share of outcomes inside the projected range (target about 80%).

### Live ledger (daily)

| Horizon | Windows | Top 5 | Universe (EW) | NASI | Excess | Hit rate | Rank IC | Inside bear-bull |
|---|---|---|---|---|---|---|---|---|
| 1m | 14 | -3.3% | -2.6% | 0.0% | -0.6% | 43% | -0.284 | 15% (58% below, 26% above, n=224) |
| 3m | 0 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| 6m | 0 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| 12m | 0 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

### Reconstructed (monthly, point-in-time data and T-bill rates)

| Horizon | Windows | Top 5 | Universe (EW) | NASI | Excess | Hit rate | Rank IC | Inside bear-bull |
|---|---|---|---|---|---|---|---|---|
| 1m | 118 | 1.8% | 1.6% | 0.7% | 0.2% | 51% | +0.120 | 13% (38% below, 50% above, n=1504) |
| 3m | 116 | 6.3% | 4.8% | 2.1% | 1.5% | 51% | +0.178 | 19% (29% below, 53% above, n=1472) |
| 6m | 113 | 12.6% | 9.8% | 4.1% | 2.8% | 56% | +0.177 | 23% (21% below, 57% above, n=1424) |
| 12m | 107 | 25.5% | 20.7% | 7.6% | 4.9% | 60% | +0.211 | 27% (15% below, 58% above, n=1328) |

## Per-signal rank IC

Mean monthly Spearman IC between each signal and the forward total return, with the share of months where IC was positive. Price signals use the full price history; valuation and quality signals need point-in-time fundamentals, so they cover fewer months.

| Signal | Source | 1m | 3m | 6m | 12m |
|---|---|---|---|---|---|
| margin_of_safety | reconstructed ledger | +0.049 (52% > 0, n=117) | +0.071 (55% > 0, n=115) | +0.074 (56% > 0, n=112) | +0.071 (56% > 0, n=106) |
| quality | reconstructed ledger | +0.088 (58% > 0, n=110) | +0.087 (64% > 0, n=108) | +0.118 (66% > 0, n=105) | +0.145 (68% > 0, n=99) |
| momentum | prices | +0.072 (60% > 0, n=109) | +0.100 (62% > 0, n=107) | +0.122 (65% > 0, n=104) | +0.173 (77% > 0, n=98) |
| dividend_yield | prices | +0.067 (60% > 0, n=121) | +0.121 (63% > 0, n=119) | +0.148 (69% > 0, n=116) | +0.215 (70% > 0, n=110) |
| low_volatility | prices | +0.028 (54% > 0, n=115) | +0.034 (52% > 0, n=113) | +0.031 (55% > 0, n=110) | +0.015 (56% > 0, n=104) |
| composite | reconstructed ledger | +0.120 (63% > 0, n=117) | +0.178 (65% > 0, n=115) | +0.177 (65% > 0, n=112) | +0.211 (72% > 0, n=106) |

## Reverse attribution

Each month start, the 5 best actual total returns over the next 3, 6 and 12 months, against the rank the point-in-time engine gave them. Misses are classified in order: event (corporate action or a one-day move over 25%), missing data, turnaround (a recent loss), macro (over 70% of the universe moved more than 10% the same way), then signal miss.

### Miss classification

| Horizon | Winners | Caught (top 5) | Event | Missing data | Turnaround | Macro | Signal miss |
|---|---|---|---|---|---|---|---|
| 3m | 595 | 212 | 18 | 121 | 13 | 38 | 193 |
| 6m | 580 | 217 | 32 | 100 | 10 | 82 | 139 |
| 12m | 550 | 239 | 45 | 76 | 3 | 69 | 118 |

### Signals that flagged the winners

Share of actual winners with a positive z-score on each signal at the start date, among winners where the signal could be computed (n). About 50% is no better than chance.

| Signal | 3m | 6m | 12m |
|---|---|---|---|
| margin_of_safety | 41% (n=466) | 40% (n=466) | 39% (n=451) |
| quality | 55% (n=466) | 60% (n=466) | 59% (n=451) |
| momentum | 46% (n=595) | 44% (n=580) | 47% (n=550) |
| dividend_yield | 47% (n=595) | 51% (n=580) | 57% (n=550) |
| low_volatility | 54% (n=595) | 54% (n=580) | 54% (n=550) |

### Latest winners

**3-month windows**

| Start | Ticker | Return | Rank given | Signals flagged | Class | Why |
|---|---|---|---|---|---|---|
| 2026-08-01 | IMH | 19.9% | 3 of 16 | momentum, low_volatility | caught | ranked 3 of 16 |
| 2026-08-01 | CARB | 18.6% | 12 of 16 | quality | signal miss | ranked outside the top 5 on available signals |
| 2026-08-01 | DTK | 17.5% | 5 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 5 of 16 |
| 2026-08-01 | EQTY | 9.5% | 4 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 4 of 16 |
| 2026-08-01 | TOTL | 5.4% | 9 of 16 | momentum, dividend_yield | signal miss | ranked outside the top 5 on available signals |
| 2026-09-01 | IMH | 2.2% | 2 of 16 | momentum, low_volatility | caught | ranked 2 of 16 |
| 2026-09-01 | EABL | 2.1% | 16 of 16 | none | signal miss | ranked outside the top 5 on available signals |
| 2026-09-01 | SBIC | 0.4% | 6 of 16 | margin_of_safety, momentum, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-09-01 | EQTY | -0.3% | 3 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 3 of 16 |
| 2026-09-01 | NCBA | -0.8% | 7 of 16 | margin_of_safety, dividend_yield | signal miss | ranked outside the top 5 on available signals |
| 2026-10-01 | SCBK | 6.6% | 13 of 16 | margin_of_safety, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-10-01 | COOP | 5.4% | 3 of 16 | margin_of_safety, quality, momentum, dividend_yield, low_volatility | caught | ranked 3 of 16 |
| 2026-10-01 | NCBA | 1.4% | 14 of 16 | margin_of_safety, dividend_yield | signal miss | ranked outside the top 5 on available signals |
| 2026-10-01 | KCB | -1.4% | 1 of 16 | margin_of_safety, quality, momentum | caught | ranked 1 of 16 |
| 2026-10-01 | DTK | -1.9% | 9 of 16 | margin_of_safety, momentum, low_volatility | signal miss | ranked outside the top 5 on available signals |

**6-month windows**

| Start | Ticker | Return | Rank given | Signals flagged | Class | Why |
|---|---|---|---|---|---|---|
| 2026-05-01 | IMH | 64.1% | 8 of 16 | margin_of_safety, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-05-01 | CARB | 40.2% | 10 of 16 | quality, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-05-01 | EQTY | 36.7% | 12 of 16 | margin_of_safety, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-05-01 | KCB | 32.6% | 7 of 16 | margin_of_safety, momentum | signal miss | ranked outside the top 5 on available signals |
| 2026-05-01 | KPLC | 32.5% | 1 of 16 | margin_of_safety, momentum, dividend_yield | caught | ranked 1 of 16 |
| 2026-06-01 | IMH | 61.1% | 12 of 16 | margin_of_safety, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-06-01 | KCB | 32.4% | 9 of 16 | margin_of_safety, quality, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-06-01 | EQTY | 29.3% | 8 of 16 | margin_of_safety, quality, dividend_yield, low_volatility | signal miss | ranked outside the top 5 on available signals |
| 2026-06-01 | KPLC | 27.0% | 7 of 16 | margin_of_safety, momentum | signal miss | ranked outside the top 5 on available signals |
| 2026-06-01 | DTK | 23.9% | 5 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 5 of 16 |
| 2026-07-01 | DTK | 27.9% | 2 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 2 of 16 |
| 2026-07-01 | KPLC | 21.9% | 11 of 16 | margin_of_safety, momentum | signal miss | ranked outside the top 5 on available signals |
| 2026-07-01 | EQTY | 21.5% | 5 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 5 of 16 |
| 2026-07-01 | KCB | 18.9% | 10 of 16 | margin_of_safety, quality | signal miss | ranked outside the top 5 on available signals |
| 2026-07-01 | COOP | 13.4% | 1 of 16 | margin_of_safety, quality, momentum, dividend_yield | caught | ranked 1 of 16 |

**12-month windows**

| Start | Ticker | Return | Rank given | Signals flagged | Class | Why |
|---|---|---|---|---|---|---|
| 2025-11-01 | IMH | 93.2% | 8 of 16 | margin_of_safety, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2025-11-01 | COOP | 79.5% | 11 of 16 | margin_of_safety, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2025-11-01 | DTK | 78.9% | 5 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 5 of 16 |
| 2025-11-01 | KPLC | 65.3% | 1 of 16 | margin_of_safety, momentum | caught | ranked 1 of 16 |
| 2025-11-01 | CARB | 56.1% | 13 of 16 | quality | macro | over 70% of the universe moved more than 10% the same way |
| 2025-12-01 | IMH | 88.5% | 15 of 16 | margin_of_safety, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2025-12-01 | DTK | 73.7% | 6 of 16 | margin_of_safety, quality, momentum, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2025-12-01 | COOP | 73.3% | 9 of 16 | margin_of_safety, dividend_yield | macro | over 70% of the universe moved more than 10% the same way |
| 2025-12-01 | KPLC | 61.9% | 3 of 16 | margin_of_safety, momentum | caught | ranked 3 of 16 |
| 2025-12-01 | SBIC | 61.4% | 4 of 16 | margin_of_safety, quality, dividend_yield, low_volatility | caught | ranked 4 of 16 |
| 2026-01-01 | IMH | 83.5% | 11 of 16 | margin_of_safety, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2026-01-01 | DTK | 71.3% | 5 of 16 | margin_of_safety, quality, momentum, low_volatility | caught | ranked 5 of 16 |
| 2026-01-01 | COOP | 68.4% | 10 of 16 | margin_of_safety, dividend_yield, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2026-01-01 | EQTY | 58.4% | 14 of 16 | margin_of_safety, low_volatility | macro | over 70% of the universe moved more than 10% the same way |
| 2026-01-01 | KPLC | 57.6% | 2 of 16 | margin_of_safety, momentum | caught | ranked 2 of 16 |

## Limitations

- Prices and fundamentals are point in time, but sourced history is short until the backfill lands, so early months rank few stocks and most early misses are missing data.
- T-bill rates and the Buy hurdle are point in time, from CBK figures published before each month. The 10-year bond yield and risk premiums are today's, so the cost of equity, fair values and margins of safety in past months still differ from what the engine would have said then. Kenyan yields ranged widely over the decade, so treat valuation signals in early months with care; price signals are unaffected.
- 89 of 144 fundamentals periods use the CMA filing deadline as their publication date. That is later than the real release for companies that report early, but it is look-ahead for any company that filed late. 53 period(s) with a stated release date, including known late filings, use that date instead.
- Total return adds dividends net of withholding tax without reinvestment and ignores trading costs. Prices are adjusted only for corporate actions recorded in data/corporate_actions.yaml.
- The universe is today's 16 counters, so delisted stocks are missing (survivorship bias).
- Calibration scales annual bear and bull projections to each horizon. The bands are valuation ranges, not price-volatility ranges, so they understate short-term dispersion; the below and above shares show which way outcomes missed. Read the 12-month figure first.
- Daily live windows overlap, so their statistics are not independent observations.
- With 16 stocks, one month's IC is noisy. Judge signals on the share of positive months and N.
