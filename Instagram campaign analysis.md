# Instagram Campaign KPI Analysis

## Scope

This analysis covers all five campaigns where `Platform` is `Instagram` in `Marketing demo.csv`.

The corrected revenue value of **₹8,400** is used for campaign **MC001** (July 2026), as specified in the data-correction message.

## KPI definitions

- **Click-Through Rate (CTR)** = Clicks / Impressions × 100
- **Conversion Rate** = Conversions / Clicks × 100
- **Cost Per Acquisition (CPA)** = Ad Spend / Conversions
- **Return on Advertising Spend (ROAS)** = Revenue / Ad Spend

## Campaign results

| Campaign ID | Month | Campaign | CTR | Conversion rate | CPA | ROAS |
|---|---|---|---:|---:|---:|---:|
| MC001 | 2026-07 | Product Launch | 1.85% | 3.34% | ₹180.95 | 2.21x |
| MC006 | 2026-08 | Festival Sale | 1.98% | 2.75% | ₹338.89 | 1.62x |
| MC011 | 2026-09 | Brand Awareness | 2.12% | 3.54% | ₹236.00 | 1.48x |
| MC016 | 2026-10 | New Flavour Promotion | 2.22% | 3.97% | ₹237.74 | 2.10x |
| MC021 | 2026-11 | Seasonal Offer | 2.99% | 3.90% | ₹160.00 | 3.44x |

## Overall Instagram performance

Overall metrics are calculated from the sum of the underlying campaign totals, not by taking a simple average of the five campaign percentages.

| Metric | Combined value |
|---|---:|
| Ad spend | ₹47,100 |
| Impressions | 262,000 |
| Clicks | 6,081 |
| Conversions | 222 |
| Revenue | ₹1,06,300 |
| **CTR** | **2.32%** |
| **Conversion rate** | **3.65%** |
| **CPA** | **₹212.16** |
| **ROAS** | **2.26x** |

## Observations

- **MC021 (Seasonal Offer)** had the highest CTR (2.99%), the lowest CPA (₹160.00), and the highest ROAS (3.44x) among the Instagram campaigns.
- **MC006 (Festival Sale)** had the highest CPA (₹338.89).
- **MC011 (Brand Awareness)** had the lowest ROAS (1.48x).
- Across all five Instagram campaigns, the combined ROAS was 2.26x: ₹2.26 in revenue for every ₹1 spent on advertising.

## Files

- `Marketing demo.csv` — source campaign data with MC001 revenue corrected to ₹8,400.
- `Instagram_campaign_KPI_results.csv` — campaign-level KPI calculations.
