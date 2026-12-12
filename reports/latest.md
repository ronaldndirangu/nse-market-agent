# NSE value report: 2026-12-12

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.

## Summary

- Universe: 16 counters; 16 had prices and sourced fundamentals.
- Undervalued picks (models agree, screens and quality pass): **0**.
- Buy candidates (base return clears the hurdle): **0**.
- Watchlist (passes quality and misses exactly one gate): EQTY, NCBA.
- Strict checks passed (separate from entry rules): **0**.

## Market context

| Input | Value | Source |
|---|---|---|
| 364-day T-bill (gross) | 8.98% | https://www.centralbank.go.ke/uploads/91_day_historical_treasury_bill_results/949987500_RESULTS%202711-091%202685-182%202641-364%20DATED%2007-12-2026.pdf |
| 364-day T-bill (net of 15% WHT) | 7.64% | computed |
| Buy hurdle (net T-bill + premium) | 12.64% | settings.yaml |
| 10-year government bond | 12.48% | https://tradingeconomics.com/kenya/government-bond-yield |
| Cost of equity at beta 1 | 20.05% | rf less default spread + beta x ERP + CRP |
| Curated assumptions reviewed | 2026-11-26 | data/macro.yaml; separate from collected rates |

## Data health

**Degraded**. Expected closing session: 2026-12-11. Verified prices: 16/16. Announcements: current (last successful check 2026-12-12). Macro rates: stale (curated assumptions 2026-11-26; T-bill results 2026-12-03).

Weekdays only; a delayed session can mean a public holiday or source lag.

Strict-rule flags require current critical evidence. A rule-based Buy with incomplete evidence still needs verification.

- TOTL: [results notice awaiting review](https://www.nse.co.ke/wp-content/uploads/TotalEnergies-Marketing-Kenya-PLC-Audited-Financial-Results-for-the-Year-Ended-31-Dec-2025.pdf). The announcement status alone does not establish whether the figures have been reviewed.

## Rates and inflation

- **T-bill source:** [CBK results](https://www.centralbank.go.ke/uploads/91_day_historical_treasury_bill_results/949987500_RESULTS%202711-091%202685-182%202641-364%20DATED%2007-12-2026.pdf), released 2026-12-03. The accepted 364-day rate is 8.9841% gross. This feeds the net T-bill comparison and Buy hurdle; it does not change the ranking weights.
- **Inflation:** 7.3% year-on-year for 2026-10 ([source](https://www.knbs.or.ke/reports/consumer-price-indices-and-inflation-rates-october-2026/)). This describes past price increases, not a forecast.
- **Purchasing power:** if inflation stayed at that rate, the net T-bill return would be about 0.3% after inflation. This is an illustration, comparing a future investment term with observed inflation. Stock projections remain nominal KES.
- **Separate assumptions:** the 10-year bond yield remains 12.48%, from an [approximate third-party source](https://tradingeconomics.com/kenya/government-bond-yield); curated assumptions were reviewed 2026-11-26. A new bill auction does not update bond yields, equity premiums or taxes.
- **Price feed:** existing NSE/AFX sources. A licensed ICE feed is not connected; credentials and public redistribution rights are still required.

- **CBK refresh failed:** CBK results links are missing. Retained dated inputs are shown above.

- **KNBS refresh failed:** HTTPSConnectionPool(host=&#x27;www.knbs.or.ke&#x27;, port=443): Max retries exceeded with url: / (Caused by SSLError(SSLCertVerificationError(1, &#x27;[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1018)&#x27;))). Retained dated inputs are shown above.

## Ranked results

| # | Ticker | Price | Fair value low / base / high | MoS | Agree | Return p.a. bear / base / bull | Quality | Momentum | Research score | Verdict | Reason | Risk |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | BAT | KES 491.75 | 278.29 / 330.16 / 382.04 | -32.9% | 0/2 | -6.6% / -0.1% / 6.1% | pass | 15.1% | 0.58 | Avoid | Price above the middle estimate | Low |
| 2 | EQTY | KES 95.50 | 46.26 / 99.52 / 138.08 | 4.2% | 1/5 | -13.0% / 13.0% / 27.8% | pass | 46.1% | 0.54 | Watch | Insufficient valuation cushion | High |
| 3 | KCB | KES 88.00 | unclear | unclear | 2/5 | unclear | pass | 42.7% | 0.47 | Avoid | Cannot value reliably | High (incomplete) |
| 4 | IMH | KES 78.00 | 29.50 / 45.52 / 81.50 | -41.6% | 0/5 | -20.7% / -7.2% / 14.0% | pass | 71.5% | 0.42 | Avoid | Price above the middle estimate | High |
| 5 | KPLC | KES 20.85 | unclear | unclear | 1/2 | unclear | pass | 63.0% | 0.32 | Avoid | Cannot value reliably | High (incomplete) |
| 6 | CARB | KES 33.85 | 16.37 / 17.88 / 19.38 | -47.2% | 0/2 | -13.2% / -9.1% / -5.1% | pass | 53.9% | 0.26 | Avoid | Price above the middle estimate | High |
| 7 | ABSA | KES 31.10 | 16.25 / 21.68 / 28.44 | -30.3% | 0/5 | -10.4% / -0.1% / 10.8% | pass | 22.1% | 0.17 | Avoid | Price above the middle estimate | Moderate |
| 8 | COOP | KES 36.55 | 20.45 / 27.71 / 33.97 | -24.2% | 0/5 | -8.2% / 2.9% / 11.7% | pass | 33.5% | 0.02 | Avoid | Price above the middle estimate | Moderate |
| 9 | DTK | KES 180.00 | unclear | unclear | 2/5 | unclear | pass | 50.0% | -0.11 | Avoid | Cannot value reliably | High (incomplete) |
| 10 | KEGN | KES 9.54 | 3.90 / 5.24 / 6.57 | -45.1% | 0/2 | -19.7% / -10.5% / -2.2% | pass | 6.0% | -0.32 | Avoid | Price above the middle estimate | High |
| 11 | TOTL | KES 44.05 | 17.91 / 18.13 / 18.35 | -58.8% | 0/2 | -21.2% / -19.4% / -17.6% | pass | 7.5% | -0.34 | Avoid | Trading or data check failed | High (incomplete) |
| 12 | SBIC | KES 270.25 | 179.38 / 199.72 / 237.52 | -26.1% | 0/5 | -2.1% / 3.0% / 10.6% | fail | 18.8% | -0.34 | Avoid | Business health check failed | Moderate |
| 13 | SCOM | KES 33.65 | 9.64 / 12.68 / 15.71 | -62.3% | 0/2 | -26.8% / -18.8% / -11.6% | pass | 13.8% | -0.35 | Avoid | Price above the middle estimate | Moderate |
| 14 | EABL | KES 277.25 | 72.22 / 92.53 / 112.83 | -66.6% | 0/2 | -29.8% / -22.6% / -16.1% | pass | 17.1% | -0.35 | Avoid | Price above the middle estimate | Moderate |
| 15 | SCBK | KES 329.00 | 171.51 / 208.93 / 218.97 | -36.5% | 0/5 | -12.5% / -5.4% / -2.3% | pass | -2.5% | -0.38 | Avoid | Price above the middle estimate | Moderate |
| 16 | NCBA | KES 88.75 | 62.26 / 92.77 / 102.81 | 4.5% | 1/5 | -0.3% / 15.0% / 20.9% | pass | 2.0% | -0.57 | Watch | Insufficient valuation cushion | Moderate |

Independent research rank = 0.3 z(dividend yield) + 0.1 z(margin of safety) + 0.4 z(momentum) + 0.2 z(quality). It ranks all stocks, including Avoids, and does not set entry verdicts. The ranking track record tests this score, not the Buy rules.

## Strict checks (separate from Buy)

A stock is marked **Strict checks passed** only when all four stricter checks pass: at least 3 valuation models agree on 15% or more upside (Valuation), the quality gate passes with a score of 0.67 or more (Quality), the liquidity, freshness and history screen passes (Screen), and the base return beats the 12.64% hurdle (Return). Risk level is rated separately from seven factors and never changes the valuation or return thresholds. These flags also require current critical live evidence. Agreement of methods is not a probability of profit.

No stock qualifies on 2026-12-12. The closest candidates and the gates they miss:

| Ticker | Tier | Gates passed | Missing | Risk |
|---|---|---|---|---|
| EQTY | Watch | 3 of 4 | Valuation: 1 of 5 models show at least 15% upside, needs 3; Macro rates: stale | High |
| NCBA | Watch | 2 of 4 | Valuation: 1 of 5 models show at least 15% upside, needs 3; Quality: quality gate pass, score 0.55, needs pass and 0.67; Macro rates: stale | Moderate |
| BAT | Avoid | 2 of 4 | Valuation: only 2 models apply to this company and the flag needs 3 to agree (sector P/E and P/B need 3 sourced peers); Return: base return -0.1% against the 12.64% hurdle; Macro rates: stale | Low |

### Risk profile

Each factor is rated Low, Moderate or High from fixed thresholds in `data/settings.yaml`. Overall risk is High when the balance sheet or events factor is High or two factors are High, and Moderate when one factor is High or three are Moderate.

| Ticker | Risk | Volatility | Beta | Liquidity | Downside | Valuation spread | Balance sheet | Events |
|---|---|---|---|---|---|---|---|---|
| EQTY | High | Moderate (31%) | Moderate (1.06) | Low (KES 145.1M) | High (-13.0%) | High (3.0x) | Low (NPL 9.5%) | Low (none) |
| NCBA | Moderate | Low (23%) | Low (0.80) | Moderate (KES 14.9M) | Moderate (-0.3%) | Moderate (1.7x) | Moderate (NPL 10.5%) | Low (none) |
| BAT | Low | Low (24%) | Low (0.59) | Moderate (KES 6.4M) | Moderate (-6.6%) | Low (1.4x) | Low (Z'' 7.09) | Low (none) |
| KCB | High (incomplete) | Moderate (28%) | High (1.33) | Low (KES 68.9M) | unclear | High (5.1x) | Moderate (NPL 15.1%) | Low (none) |
| IMH | High | Moderate (31%) | Moderate (1.13) | Low (KES 21.4M) | High (-20.7%) | High (2.8x) | Low (NPL 9.0%) | Low (none) |
| KPLC | High (incomplete) | High (36%) | High (1.71) | Moderate (KES 17.8M) | unclear | High (5.9x) | n/a | Low (none) |

## Picks

No counter passed every rule this week. The closest candidates follow.

### Equity Group Holdings (EQTY): Watch, High risk

- **Verdict: Watch. Insufficient valuation cushion.**
- **Why:** The middle case is 13.0% a year over 3 years, above the 12.64% return hurdle. Clearing this hurdle alone does not qualify a stock. 1 of 5 methods estimate at least 15% upside; 3 must agree. This cushion allows for errors in the estimates.
- **What would change it:** With every estimate held fixed, the valuation cushion rule passes at KES 86.54 or lower. This is a conditional rule threshold, not a price target or a Buy instruction. Peer prices, bond yields and new filings can move the estimates. All other entry and evidence checks still apply.
- **What to verify:** Read the annual filing and any more recent interim results; verify earnings, dividends and share changes. Review company notices and the assumptions behind the valuation; a fresh feed does not prove accuracy. Macro rates: stale
- **Already own it?** These entry rules do not decide whether to sell an existing holding.
- **Valuation:** last close KES 95.50 on 2026-12-11. Fair value range KES 46.26 to KES 138.08, base KES 99.52, a margin of safety of 4.2%. 1 of 5 models value it at least 15% above the price (needs 3).
- **Models:** Peer earnings multiple KES 138.08 (agrees); Peer book-value multiple KES 101.59; Bank book-value model KES 99.52; Earnings power KES 69.84; Dividend model KES 46.26.
- **Inputs:** FY2025 results: EPS KES 19.07, book value per share KES 82.02, DPS KES 5.75. P/E 5.0, P/B 1.16. Average ROE 23.1%, sustainable growth 7.0%, cost of equity 20.3% (beta 1.06).
- **Projected annual return over 3 years (net of costs and withholding tax):** bear -13.0%, base 13.0%, bull 27.8%. Net dividend yield 5.7%. The 364-day T-bill nets 7.6%; the buy hurdle is 12.6%.
- **Quality:** Piotroski 5/5 signals, NPL ratio 9.5%, change -1.0pp (ok); quality gate passes.
- **Momentum (average of 6 and 12 month returns, skipping the last month):** 46.1%.
- **Risk profile: High.** High risk: bear case -13.0% a year; fair value spread 3.0x (46.3 to 138.1); volatility 31% (+1 more).
- **Risks:**
  - Bear case (-13.0%) trails the net T-bill yield (7.6%).
  - Models disagree widely (high fair value is more than twice the low).
  - Kenyan market risks: shilling depreciation, interest-rate and tax policy changes, thin trading.
- **Source:** [FY2025 results](https://www.use.or.ug/uploads/46d239d2-356e-4c5c-a297-7ed44d72f790.pdf)

### NCBA Group (NCBA): Watch, Moderate risk

- **Verdict: Watch. Insufficient valuation cushion.**
- **Why:** The middle case is 15.0% a year over 3 years, above the 12.64% return hurdle. Clearing this hurdle alone does not qualify a stock. 1 of 5 methods estimate at least 15% upside; 3 must agree. This cushion allows for errors in the estimates.
- **What would change it:** With every estimate held fixed, the valuation cushion rule passes at KES 80.66 or lower. This is a conditional rule threshold, not a price target or a Buy instruction. Peer prices, bond yields and new filings can move the estimates. All other entry and evidence checks still apply.
- **What to verify:** Read the annual filing and any more recent interim results; verify earnings, dividends and share changes. Review company notices and the assumptions behind the valuation; a fresh feed does not prove accuracy. Macro rates: stale
- **Already own it?** These entry rules do not decide whether to sell an existing holding.
- **Valuation:** last close KES 88.75 on 2026-12-11. Fair value range KES 62.26 to KES 102.81, base KES 92.77, a margin of safety of 4.5%. 1 of 5 models value it at least 15% above the price (needs 3).
- **Models:** Peer earnings multiple KES 102.81 (agrees); Peer book-value multiple KES 95.82; Bank book-value model KES 92.77; Earnings power KES 70.30; Dividend model KES 62.26.
- **Inputs:** FY2025 results: EPS KES 14.20, book value per share KES 77.36, DPS KES 7.10. P/E 6.2, P/B 1.15. Average ROE 21.6%, sustainable growth 7.0%, cost of equity 19.2% (beta 0.80).
- **Projected annual return over 3 years (net of costs and withholding tax):** bear -0.3%, base 15.0%, bull 20.9%. Net dividend yield 7.6%. The 364-day T-bill nets 7.6%; the buy hurdle is 12.6%.
- **Quality:** Piotroski 3/5 signals, NPL ratio 10.5%, change +0.3pp (rising); quality gate passes.
- **Momentum (average of 6 and 12 month returns, skipping the last month):** 2.0%.
- **Risk profile: Moderate.** Moderate risk: turnover KES 14.9M a day; bear case -0.3% a year; fair value spread 1.7x (62.3 to 102.8) (+1 more).
- **Risks:**
  - NPL ratio rising to 10.5%
  - Bear case (-0.3%) trails the net T-bill yield (7.6%).
  - Kenyan market risks: shilling depreciation, interest-rate and tax policy changes, thin trading.
- **Source:** [FY2025 results](https://ncbagroup.com/wp-content/uploads/2026/06/NCBA-Group-Plc-Annual-2025-Integrated-Report.pdf)

## Exclusions and screen failures

| Ticker | Reason |
|---|---|
| TOTL | illiquid (avg turnover KES 490,035) |
| SBIC | Piotroski 2/5 below gate |
| BRIT | Insurer: needs embedded-value model (not built) |
| JUB | Insurer: needs embedded-value model (not built) |
| CIC | Insurer: needs embedded-value model (not built) |
| KNRE | Insurer: needs embedded-value model (not built) |

## Data gaps

- EQTY: H1-2026 omits total_equity (only equity including NCI was printed) and shares_outstanding
- EQTY: FY2025 deposits were later restated to 1,443,458.895
- EQTY: FY2016-FY2018 not recorded; 2016-2019 integrated reports and CBK-format statements not found at probed equitygroupholdings.com or nse.co.ke URLs (site HTML blocked by Incapsula, so listings could not be browsed)
- EQTY: FY2019 dps omitted; the 2019 dividend (KES 9.5bn total) was declared and then withdrawn in 2020 to protect core capital, and the per-share amount was not printed in the documents opened
- EQTY: FY2019 roe, cost_to_income and core_capital_ratio come from the FY2020 investor briefing presentation, whose direct PDF URL was not captured (cited via the investor relations page)
- KCB: H1-2026 EPS is annualised as printed (interim periods only feed the NPL trend, not valuations)
- KCB: source_url values point to IR listing pages because the PDFs are signed download links
- KCB: FY2023 EPS conflict: 11.26 (FY2024 comparative, used) vs 11.41 (FY2023 abridged statements)
- KCB: Core capital and NPL differ between financial statements and press releases; statement figures used
- KCB: FY2016-FY2018 not recorded; KCB IR site only hosts FY2020 and FY2022 CBK-format statements and 2020+ integrated reports, older documents not found on a primary source
- KCB: FY2019 eps printed 8.11 in FY2020 statement comparative; 2020 integrated report restates FY2019 basic EPS to 7.83 (NBK share swap, 3,213m weighted shares); 8.11 recorded as printed
- KCB: FY2019 npl_ratio computed from statement gross NPL 63,396m; 2020 integrated report narrative cites FY2019 NPLs of KES 66.2bn (11.3%), not reconciled
- KCB: core_capital_ratio and gross NPL taken from the CBK-format statements (group); integrated report ratios may differ slightly
- ABSA: H1-2026 omits shares_outstanding
- ABSA: Core capital ratio is Bank level, not Group
- ABSA: core_capital_ratio is Bank level (Tier 1 / total RWA), not Group
- ABSA: FY2016-FY2018 published as Barclays Bank of Kenya Limited (ticker BBK); rebrand to Absa Bank Kenya in 2019/2020
- ABSA: FY2017-FY2020 npl_ratio read from the Absa vs industry gross NPL ratio chart in the 2022 integrated report (later publication); CBK-format cross-checks computed 7.17% (FY2017), 6.57% (FY2019), 7.59% (FY2020)
- ABSA: FY2018 npl_ratio 6.8% (2022 IR chart) conflicts with the 2018 annual report narrative 'NPLs was 5.8%' (different basis, not reconciled)
- ABSA: cost_to_income for FY2019-FY2020 is the normalised ratio (excludes Barclays separation costs; headline 56% FY2019, 58% FY2020); these match (opex less impairment) / total income computed from the CBK-format statements
- ABSA: roe is headline; normalised ROE was 18.4% (FY2019) and 14% (FY2020)
- ABSA: FY2020 dividend suspended (COVID-19); dps recorded as 0
- ABSA: FY2019 CBK-format statement on the IR site is a scanned image; FY2019 taken from the 2019 integrated report
- COOP: FY2023 NPL is the original 16.1% (restated to 16.7%)
- COOP: FY2016 not recorded; only source found is the 2018/2019 annual report five-year summaries (KSh billion, one decimal; PAT includes minority interest; FY2016 NPL printed 4.6% in AR 2018 vs 4.3% in AR 2019); no FY2016/FY2017 CBK statement or 2017 annual report found on co-opbank.co.ke
- COOP: FY2018 npl_ratio 11.2% as printed in FY2018 presentation; FY2019 annual report and presentation restate FY2018 NPL to 10.3% (IFRS 9 / definition change)
- COOP: FY2018 total_assets 413,670.710m per 2018 annual report; FY2019 CBK statement comparative prints 413,413.215m (restated); original recorded
- COOP: FY2017 npl_ratio 7.1% per AR 2018 five-year summary; AR 2019 five-year summary prints 7.0%
- COOP: FY2020 npl_ratio printed 18.1% in IR 2020 key highlights and 18.2% (group) elsewhere in IR 2020; 18.1% recorded; bank-only 16.5%
- COOP: FY2021 npl_ratio 14% group as printed (one decimal not available); bank-only 12.7%
- COOP: shares_outstanding 5,867,174,695 issued shares per 2022 integrated report shareholder profile (balance sheet share capital prints KES 5,867,180k); constant over FY2017-FY2022
- COOP: net_income and total_equity are attributable to equity holders of the parent (non-controlling interests excluded), taken from annual/integrated reports; CBK-format statements print total equity including NCI
- SCBK: EPS is on ordinary profit after preference dividends, so it differs from net_income / shares
- SCBK: total_equity includes about KES 2.8bn of preference shares and capital grants, so derived BVPS is slightly high
- SCBK: ROE is Cytonn-computed (the company prints none); H1-2026 NPL is press-release text quoted by media
- SCBK: H1-2026 omits shares_outstanding; core capital ratio is Bank level
- SCBK: EPS is on ordinary profit after KES 168m preference dividends, so it differs from net_income / shares (checked, (NI - 168) / shares matches EPS for every year)
- SCBK: FY2016-FY2019 EPS and shares are as originally published on 343.511m shares (before the 2020 1-for-10 bonus); AR2022 restates FY2019 EPS to 21.36 and FY2018 to 20.99
- SCBK: roe is computed as net_income / closing total_equity (the company prints none; its "return on capital employed" is a different measure)
- SCBK: cost_to_income is computed as operating expenses (excluding impairment) / operating income from the five-year summaries; the printed rounded ratio agrees
- SCBK: npl_ratio FY2022-FY2020 is computed from stage 3 / gross loans in the credit-quality tables; FY2019-FY2016 are the printed five-year ratios, rounded to whole percent. The five-year table prints 15% for FY2020, which conflicts with the 10.1% stage-3 computation, so the computed value is used
- SCBK: FY2018 annual report not obtained; FY2018 values are comparatives in the FY2019 annual report, so they are post-IFRS 9 transition but not necessarily as originally published, and the publication date is the deadline
- SCBK: FY2019 dps 12.50 is the amount approved after the final dividend was cut from 15.00 to 7.50 because of COVID-19; the original declaration was 20.00
- SCBK: FY2016, FY2018 and FY2023 CBK-format statements are scanned images; annual reports used instead
- SCBK: core_capital_ratio is Bank level
- NCBA: H1-2026 net_loans uses the CBK format line, a different definition from the FY IFRS line
- NCBA: H1-2026 omits shares_outstanding; Nedbank tender offer (unconditional 2026-10-19) did not change the share count
- NCBA: FY2017 and FY2016 (NIC Group) not recorded. NIC primary documents are only on the Wayback Machine (nic-bank.com uploads) and downloads returned HTTP 429 repeatedly; no NSE or mirror copy found for FY2017
- NCBA: FY2019 is the merger year under reverse-acquisition accounting. Consolidated figures are heritage CBA to 1 October 2019 and NCBA after; they include a KES 4,161m bargain purchase gain and about KES 1.1bn merger costs. The FY2019 annual report's 2018 comparatives are CBA, so they are not used for FY2018
- NCBA: FY2019 EPS 8.67 is as published on 902.391m weighted shares; net_income / closing shares (1,497.745m) gives 5.22, so the EPS check fails by construction. FY2020 report restates FY2019 EPS to 7.45 after the 2020 1-for-10 bonus
- NCBA: FY2019 dps 0.25 is the interim paid by NIC; the proposed final 1.50 (total 1.75) was rescinded because of COVID-19
- NCBA: FY2018 is NIC Group from the audited 31 Dec 2018 column of the CBK-format Q1 2019 statement. net_income is profit after tax including NCI (the statement does not split it); printed EPS 6.06 on 703.94m shares implies attributable profit of about KES 4,266m. npl_ratio uses gross loans reconstructed as net loans + provisions + interest in suspense
- NCBA: core_capital_ratio FY2019-FY2022 is NCBA Bank Kenya (bank-level); FY2018 is NIC Group
- NCBA: npl_ratio computed as stage 3 / gross loans (FY2019-FY2022) and gross NPL / reconstructed gross loans (FY2018)
- NCBA: roe FY2022-FY2021 printed; FY2020, FY2019 and FY2018 computed as net_income / closing total_equity
- NCBA: cost_to_income computed as operating expenses excluding impairment / operating income in every year
- IMH: FY2024 values are the original OCR-read figures; the FY2025 release restated FY2024 (EPS 8.90)
- IMH: Private placement on 2025-05-21 raised shares from 1,653.6m to 1,740.1m (derived; no document prints the total)
- IMH: ROE and cost-to-income are integer-rounded by the company; H1-2026 NPL is the text '9%'
- DTK: H1-2026 statements are image-only and were read by OCR; H1-2026 omits EPS and core capital
- SBIC: H1-2026 net_loans and deposits are at KES 0.1bn precision; core capital ratio is Bank level
- SBIC: FY2024 DPS conflict: 20.74 (used) vs 20.83
- SBIC: FY2020 and FY2018 are prior-year comparatives (FY2021 integrated report and FY2019 audited financial statements); the as-originally-published FY2020 and FY2018 reports were not opened, so published dates use the deadline basis. FY2016 is the comparative in the FY2017 audited financial statements (same IAS 39 basis)
- SBIC: npl_ratio computed in every year as stage 3 (IFRS 9, FY2018-FY2022) or gross non-performing loans (IAS 39, FY2016-FY2017) / gross loans to customers. The annual reports' headline "NPL ratio" uses a different basis (FY2022 9.07%, FY2021 9.25%); the repo FY2025 record uses the presentation ratio
- SBIC: core_capital_ratio is Stanbic Bank Kenya Limited (bank-level) in every year. FY2017 printed 15.0%; core 30,969m / RWA 207,629m computes to 14.9%
- SBIC: FY2019 dps 7.05 is interim 1.25 + final 5.80 per the dividend note table (KShs 2,787m); the narrative text quotes a final of KShs 5.82 and a total of about KShs 7
- SBIC: FY2020 roe printed 10.4% in the five-year reviews (one FY2022 report table shows 10.3%); FY2016 roe computed as net_income / closing total_equity because FY2015 equity was not opened
- SCOM: Audited IFRS figures include the IAS 29 (Ethiopia hyperinflation) impact; press-release headline profit excludes it
- SCOM: H1-FY2027 is unaudited and reflects an IFRS 15 policy change, so comparatives may differ
- SCOM: H1-FY2027 omits dps, long_term_debt and gross_profit (not printed)
- SCOM: gross_profit omitted for all periods: Safaricom's income statement prints no gross profit line (consistent with existing records).
- SCOM: FY2017 not recorded: no FY2017 or FY2018 annual results file is on nse.co.ke (the media library jumps from the FY2016 release to the HY Sep 2018 release), safaricom.co.ke returns Incapsula 403, and the africanfinancials mirror returns Wordfence 403.
- SCOM: FY2018-FY2020 come from releases printed in KShs billions to 2 decimals (precision about +/-5m); FY2021-FY2023 are in KShs millions.
- SCOM: Accounting basis changes: FY2018 is IAS 18 / IAS 17 (prior-year comparative in the FY2019 release); FY2019 is the IFRS 15 'as reported' column, pre-IFRS 16; FY2020 onward is IFRS 16.
- SCOM: FY2018-FY2021 releases use a capital-employed balance sheet layout; total_assets (NCA + CA) and total_liabilities (NCL + CL) are computed and tie to equity exactly.
- SCOM: long_term_debt 0 for FY2018-FY2021: all bank borrowings are classified as current; FY2021 non-current liabilities (17,541.7) are not itemised and are not borrowings per the borrowings paragraph.
- SCOM: operating_cash_flow missing for FY2018 (FY2019 release prints only free cash flow); FY2019 operating_cash_flow is the prior-year comparative in the FY2020 release.
- SCOM: FY2018 dps derived from the proposed dividend reserve; FY2019 dps includes the 0.62 special dividend.
- SCOM: EPS is printed to one decimal (FY2023 1.6, FY2022 1.7); net_income/shares gives 1.554 and 1.738, within the 5% check against the rounded print.
- SCOM: total_liabilities + total_equity (parent) is lower than total_assets by the non-controlling interest (FY2023 75,810.0; FY2022 40,232.3, mainly Safaricom Ethiopia); TL + parent equity + NCI ties exactly.
- EABL: FY2026 final dividend 8.70 is proposed; AGM approval not verified
- EABL: total_liabilities computed as non-current + current liabilities for every period, so it EXCLUDES non-controlling interests; total_assets = total_liabilities + total_equity (parent) + NCI ties exactly in every year (this is the same arithmetic as the existing FY2024 record, whose note says 'includes NCI' but whose numbers also tie only after adding NCI).
- EABL: FY2017-FY2022 annual reports print no operating profit line; ebit for those years is computed as gross profit - selling and distribution - administrative - other expenses (= profit before tax + finance costs - finance income). The FY2023 AR prints FY2022 operating profit as 28,252.250, which equals this computation.
- EABL: long_term_debt = non-current borrowings only; non-current lease liabilities (from FY2020, IFRS 16) and finance lease liabilities (FY2017) are excluded and stated in each source_note.
- EABL: FY2021 dps recorded as 0: the directors declared no interim or final dividend for the year (COVID-19).
- BAT: FY2025 final dividend 60 is proposed; AGM approval not verified
- BAT: H1-2026 omits ebit, gross_profit and retained_earnings (not comparable or not printed)
- BAT: Full annual reports on batkenya.com (and africanfinancials mirrors) return HTTP 403; every period is taken from the condensed audited results announcement filed on nse.co.ke (KShs millions).
- BAT: gross_profit omitted for all periods: the announcements print only net revenue and a single 'cost of operations' line (total operating costs), no cost of sales or gross profit.
- BAT: long_term_debt omitted for all periods: the condensed balance sheet prints only total non-current liabilities (deferred tax, lease liabilities, etc.) with no borrowings line.
- BAT: total_assets computed as non-current + current assets and total_liabilities as non-current + current liabilities; total_equity = shareholders' funds (no NCI). TA = TL + TE ties exactly in every period.
- BAT: FY2022, FY2021 and FY2020 announcements are image-only PDFs; values were read with OCR (Windows.Media.Ocr) and verified by internal totals; FY2022 also matches the comparatives in the text-based FY2023 announcement.
- BAT: Later re-presentations not used (originals recorded): FY2021 operating cash flow 6,240 shown as 6,235 in the FY2022 announcement; FY2019 operating cash flow 7,684 shown as 7,635, and FY2019 current assets/current liabilities 11,122/10,221 shown as 11,251/10,350 (net working capital unchanged at 901), in the FY2020 announcement.
- BAT: FY2018 is a prior-year comparative from the FY2019 announcement (the original FY2018 announcement is not on nse.co.ke). The FY2019 statement of changes in equity shows an accounting policy change of -14 to retained earnings at 1 Jan 2018. FY2018 dps 35.00 derived from the printed dividend for the year of KSh 3,500m / 100m shares (per-share amount not printed).
- BAT: FY2017 and FY2016 not recorded: no BAT Kenya results files exist on nse.co.ke for those years and batkenya.com returns 403. A web search summary quoted FY2017 figures, but the underlying document could not be opened, so nothing was recorded.
- CARB: FY2026 dps 2.00 is the proposed final only; AGM approval not verified
- CARB: Balance-sheet pages are image-only; some fields were read by OCR and checked by arithmetic ties
- CARB: Group (consolidated) figures, KSh thousands converted to millions (3 decimals). revenue = turnover / operating revenue from CO2 sales (repo convention). ebit = profit before tax + finance costs (operating profit including other income and fair-value items, repo convention); FY2017-FY2021 have no finance costs, so ebit = profit before tax. total_assets and total_liabilities computed (non-current + current), each matching total equity + liabilities as printed. shares_outstanding 254.852m for every year (no bonus issue or split in FY2017-FY2023).
- CARB: FY2017 and FY2018 revenue: the annual reports print a broader 'Revenue' line that includes interest, rental and dividend income (FY2018: 753.164). The recorded revenue is operating revenue from note 5 (FY2018 565.508; FY2017 589.380) to match later years, where turnover excludes investment income. FY2018 gross_profit is derived as operating revenue 565.508 - cost of sales 206.292.
- CARB: FY2017 printed 'Operating profit' (273.922) excludes finance income and fair-value items, so ebit uses profit before tax (456.656) for consistency with the repo convention.
- CARB: FY2017 values are as originally published in the 2017 annual report; the 2018 annual report restates the FY2017 comparatives for current assets (1,039.302 vs 1,008.052) and operating cash flow (327.107 vs 326.574).
- CARB: FY2019 EPS: the results announcement narrative says KSh 1.03 while the income statement table (and the FY2020 annual report comparative) shows 1.04; 1.04 recorded (264.589 / 254.852 = 1.038).
- CARB: long_term_debt = non-current borrowings: none on the balance sheet for FY2017-FY2021 (recorded as 0); FY2022 40.197 and FY2023 205.491.
- CARB: dps = total dividend declared for the fiscal year: final 0.70 for FY2017-FY2020; FY2021 1.60 = final 0.70 + special 0.90; FY2022 and FY2023 final 1.70 each.
- KEGN: FY2026 dps 0.75 is the proposed final only; AGM approval not verified
- KEGN: Company-only statements; no gross_profit line
- KEGN: Company-only statements as in the repo (KenGen files no group accounts in its results announcements); KShs millions; shares_outstanding 6,594.522m for every period (no share issues after the 2016 rights issue). kengen.co.ke serves a JavaScript bot-challenge page, so every period is taken from nse.co.ke filings.
- KEGN: gross_profit omitted for all periods: KenGen prints revenue, reimbursable expenses and operating expenses but no cost of sales or gross profit line (same as the repo records). ebit = operating profit as printed.
- KEGN: FY2017 not recorded: no FY2017 or FY2018 annual results announcement exists on nse.co.ke. The two 'abridged results for the year ended 30 June 2017' files (kengen-ltd-abridged-financial-statements-notice-of-agm.pdf and the AGM notice variant) contain only the Auditor-General's report and the AGM notice, with no financial statements, and no half-year Dec 2017 report (which would carry June 2017 columns) was found.
- KEGN: FY2022 is partial: no FY2022 or FY2023 annual results file is on nse.co.ke and the FY2024 announcement carries only FY2023 comparatives. Only the audited 30 June 2022 balance-sheet column and the 1 July 2022 equity opening in the HY Dec 2022 report were found, so revenue, ebit, net_income, eps, operating_cash_flow and long_term_debt are omitted for FY2022. FY2022 dps 0.20 is derived from the dividend of KShs 1,319m paid in the HY Dec 2022 equity statement / 6,594.522m shares. FY2022 release was delayed (CMA-approved extension to 30 Nov 2022, notice dated 27 Oct 2022).
- KEGN: FY2022 later restated: the FY2024 announcement shows equity at 1 July 2022 of 274,597 and retained earnings 106,686, against 275,082 and 108,024 in the HY Dec 2022 report (originals recorded). The HY Dec 2022 report also restated equity at 1 July 2021 to 206,982 (originally published as 210,323 at 30 June 2021; retained-earnings adjustment of -1,753).
- KEGN: long_term_debt omitted for FY2022, FY2021 and FY2018: those condensed statements print only total non-current liabilities with no borrowings line. FY2023, FY2020 and FY2019 use the non-current borrowings line (repo convention).
- KEGN: FY2019 audited release was delayed: the HY Dec 2019 report published the FY2019 column as unaudited and stated the audit was not complete. FY2019 is recorded from the audited prior-year comparative in the FY2020 annual report (approved 27 Jan 2021), so published uses that date (conservative); the unaudited FY2019 figures in the HY Dec 2019 report are identical.
- KEGN: FY2020 release was delayed: financial statements approved by the Board on 27 Jan 2021 (published = approval date, noted).
- KEGN: FY2023 operating_cash_flow (23,227) is 'net cash generated from operating activities' in the FY2024 summary cash-flow statement; that summary shows FY2024 as 35,650 while the repo FY2024 record carries 36,845, so the repo may use a different cash-flow line. Treat FY2023 OCF comparability with the repo as unverified.
- KEGN: FY2018 dps 0.40 derived from dividends declared in FY2019 of KShs 2,638m (FY2020 annual report equity statement) / 6,594.522m shares; the per-share amount was not printed in an FY2018 source.
- KPLC: FY2026 final dividend 1.20 is proposed; AGM approval not verified
- KPLC: FY2026 omits retained_earnings, long_term_debt and shares_outstanding (one-page condensed announcement), so no FY2026 BVPS
- KPLC: Company-only statements
- KPLC: Company (not group) statements, matching existing KPLC records. revenue = revenue from contracts with customers (electricity sales + foreign exchange adjustment + fuel cost charge), excluding other operating income; ebit = printed 'Operating profit' (includes other operating income); total_liabilities computed as non-current + current liabilities; long_term_debt = non-current 'Borrowings' only (non-current lease liabilities and the 43.0 preference shares excluded).
- KPLC: FY2023 statement pages in the original FY2023 annual report are images (not text-extractable); values taken from the prior-year comparative in the FY2024 annual report, which agree with the original FY2023 audited results announcement (KES millions) of 26 Oct 2023.
- KPLC: Restatements (originals recorded): FY2017 restated in FY2018 report (net_income 7,266.131 -> 5,280.425; EPS 3.72 -> 2.71; total_equity 69,961.655 -> 63,333.617; deferred tax and other corrections). FY2018 restated in FY2019 report (net_income 1,917.992 -> 3,268.626; EPS 0.98 -> 1.67; total_equity 64,207.389 -> 60,622.423; revenue 125,854.230 -> 131,378.974). FY2022 restated in FY2023 report (net_income 3,504.289 -> 3,263; total_equity 60,179.394 -> 59,633).
- KPLC: Reclassifications (originals recorded): FY2019 balance sheet re-presented in FY2020 report (total_assets 328,004.926 -> 328,494.615; operating_cash_flow 26,750.718 -> 26,839.031). FY2021 re-presented in FY2022 report (total_assets 332,230.125 -> 331,206.664; long_term_debt 91,042.791 -> 90,247.806; operating_cash_flow 32,466.340 -> 33,489.802).
- KPLC: Delayed reporting: FY2018 statements approved 22 Nov 2018, FY2019 approved 4 Sep 2020 and FY2020 approved 25 Feb 2021 (all past the 30 Oct deadline), so those three records use published_basis noted with the board approval date; the public announcement may have followed by a few days.
- KPLC: FY2022 annual report cash-flow page header mislabels its columns as 2021/2020; the values are FY2022/FY2021 (they tie to the FY2021 report).
- TOTL: shares_outstanding includes 454.477m redeemable preference shares, matching the printed EPS
- TOTL: No ebit or long_term_debt lines in the statements
- TOTL: Single-entity statements (Total Kenya / TotalEnergies Marketing Kenya files no group accounts), KShs thousands converted to millions. revenue = net sales after indirect taxes and duties. total_liabilities computed as non-current + current liabilities, which equals total assets - total equity for every period. shares_outstanding 629.542m = 175.065m ordinary + 454.477m redeemable preference shares (repo convention); the printed EPS ties to profit / 629.542m in every year FY2016-FY2022.
- TOTL: ebit and long_term_debt omitted for all periods: the statements have no operating-profit subtotal, and no non-current borrowings exist (only short-term borrowings inside current liabilities, e.g. 6,200 in FY2022, 748.6 in FY2019, 5,168.4 in FY2017, 3,804.2 in FY2016). Same treatment as the repo records.
- TOTL: current_assets excludes 'non-current assets classified as held for sale' (24.364) for FY2017-FY2022, as presented. The original FY2016 report included that amount within trade receivables (current assets 25,379.5 as recorded); the FY2017 report restates FY2016 current assets to 25,355.1 with 24.364 shown separately. The FY2018 balance sheet (HY June 2019 report) shows no separate held-for-sale line, so 27,261.3 is as printed.
- TOTL: FY2018 is partial: no FY2018 or FY2019 annual results announcement is on nse.co.ke (media API searched for 'total kenya', 'total kenya plc audited' and '2018'). The balance sheet comes from the 31 Dec 2018 comparative column of the HY June 2019 unaudited report (dated 29 Aug 2019). revenue, gross_profit, net_income, eps and operating_cash_flow omitted; net income is not back-derived from the retained-earnings movement because IFRS 9 opening adjustments in 2018 could distort it. FY2018 dps 1.30 derived from 'Dividends declared - 2018' of 818,405 in the HY June 2019 equity statement / 629.542m.
- TOTL: FY2019 and FY2022 are prior-year comparatives (FY2020 and FY2023 annual reports respectively); the original FY2019 and FY2022 announcements are not on nse.co.ke.
- TOTL: Most pre-2022 NSE files are scanned images; values were read from rendered page images (FY2016, FY2017, FY2018, FY2019, FY2020, FY2021) and cross-checked by the balance-sheet identity and EPS = profit / 629.542m.
- Manufacturing (BAT, CARB, EABL): fewer than 3 sourced peers, so no sector P/E or P/B model. These stocks get under 3 valuation models and cannot pass the strict checks until more peers are sourced
- Energy (KPLC, KEGN, TOTL): fewer than 3 sourced peers, so no sector P/E or P/B model. These stocks get under 3 valuation models and cannot pass the strict checks until more peers are sourced
- Telecommunication (SCOM): fewer than 3 sourced peers, so no sector P/E or P/B model. These stocks get under 3 valuation models and cannot pass the strict checks until more peers are sourced

## Method

- **Screen:** average turnover of at least KES 1,000,000 per session, at least 3 sourced annual periods, positive EPS, not suspended, price no older than 7 days, latest annual period ended no more than 540 days ago (results are due within 4 months of year end).
- **Models:** banks use justified P/B = BVPS x (ROE - g) / (ke - g). Dividend payers use Gordon V = DPS x (1 + g) / (ke - g). Every counter gets earnings power value (3-year average EPS / ke), and sector median P/E and P/B when at least 3 peers have them. The Graham number is left out: its fixed 22.5 multiple assumes far lower interest rates than Kenya's, so it overstates value here. When the highest model value is more than 3x the lowest, the models disagree too much to trust and the stock is rated Avoid.
- **Cost of equity:** ke = (10-year bond - default spread) + beta x 4.23% + country risk premium 9.71%. Beta is a Blume-adjusted weekly beta against an equal-weight index of the universe.
- **Growth:** g = average ROE x retention, clipped to 0% to 7% and kept 2% below ke.
- **Undervalued:** at least max(2, half) of the models show a margin of safety of 15% or more, the models agree within 3x, all screens pass and the quality gate passes.
- **Projected return:** net dividend yield + (1 + g) x (V / P)^(1/3) - 1 - round-trip costs spread over the horizon. Bear uses the low fair value and g - 2pp; bull uses the high fair value and g + 2pp.
- **Quality gate:** Piotroski F-score share, Altman Z'' (non-financials), bank NPL trend and profit-warning keywords in NSE announcements over the last 180 days.
- **Risk profile:** seven factors (volatility, beta, liquidity, bear-case return, fair value spread, balance sheet and warning announcements) rated Low, Moderate or High from fixed thresholds. Shown beside the status; it never changes it.
- **Strict checks passed:** a Buy candidate where at least three models agree and the quality score is 0.67 or more, with current critical live evidence. Agreement of methods is not a probability of profit. Sector P/E and P/B need enough sourced peers, so most non-banks have only two models and cannot be flagged yet.
- **AI:** No AI is used anywhere in this pipeline. Screening, valuation, quality checks, projected returns, ranking and this text all come from deterministic code and fixed templates. GitHub Models, the only free AI option considered, was retired on 2026-07-30, so the optional AI review step is not wired in.
- Generated by nse-market-agent 0.1.0.

> **Not financial advice.** This report is generated automatically from public data and fixed rules. It is not financial advice, an offer, or a recommendation to buy or sell any security. Figures can be wrong or stale. Verify everything against company filings and consult a licensed adviser before investing.
