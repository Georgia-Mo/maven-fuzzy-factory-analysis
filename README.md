# Maven Fuzzy Factory — E-commerce Analytics

I used **PostgreSQL, Python and Power BI** to study how traffic and revenue changed over three years, where visitors left the purchase funnel and whether the new landing page had a lower bounce rate.

[Power BI report](powerbi/maven_dashboard.pbix) · [Device model](python/01_device_gee_analysis.ipynb) · [A/B test notebook](python/02_ab_test_analysis.ipynb) · [Deneb visuals](powerbi/deneb/) · [SQL queries](sql/analysis/)

## Key findings

- **Growth.** Monthly revenue grew from $4,949 to $129,133. Traffic grew more than sixfold and conversion rose from 2.65% to 8.69%.
- **Funnel.** The product detail page had the highest drop-off rate. The largest desktop–mobile gap appeared one step earlier, when visitors moved from the product listing to a product detail page.
- **Landing pages.** The new page's bounce rate was 53.00%. The homepage rate was 53.50% across all traffic and 58.63% within the campaign that sent visitors to both pages. Only the campaign comparison showed a statistically significant difference.

## Dashboard and analysis

### 1. Growth & Acquisition

**April 2012 – February 2015 · 455,909 sessions · 35 complete months**

![Growth & Acquisition](images/images01_growth_acquisition.png)

On the Overview page, select sessions, revenue, conversion rate, average order value or revenue per session. Select a channel to see how that metric changed over time. The sparklines use a shared scale for each metric. Gaps in Paid Social indicate months with no recorded sessions.

<details>
<summary>See the interactive metric and channel selection</summary>

![Interactive Growth & Acquisition](images/gif01_growth_acquisition_interactive.gif)

</details>

#### How did the business grow?

| Metric | April 2012 | February 2015 |
|---|---:|---:|
| Sessions | 3,734 | 23,778 |
| Gross revenue | $4,949 | $129,133 |
| Purchase conversion | 2.65% | 8.69% |
| Average order value | $49.99 | $62.47 |
| Revenue per session | $1.33 | $5.43 |

Across the 35 complete months, 30,999 of 455,909 sessions ended in a purchase (6.80%), generating **$1.86 million in gross revenue**.

#### How did the acquisition channels compare?

| Channel | Sessions | Purchase conversion | Revenue per session |
|---|---:|---:|---:|
| Paid Search | 365,456 | 6.79% | $4.05 |
| Organic Search | 41,488 | 7.49% | $4.51 |
| Direct | 38,280 | 7.16% | $4.36 |
| Paid Social | 10,685 | 3.21% | $2.08 |

Paid Search supplied 80.2% of sessions. Organic Search had the highest conversion rate and revenue per session. Without advertising costs, I cannot tell which channel was most profitable. Revenue here is gross order value before refunds.

The Overview page excludes March 2012 and March 2015 because both months are incomplete. Including them brings the total to 472,871 sessions for the funnel analysis.

### 2. Funnel & Device

**19 March 2012 – 19 March 2015 · 472,871 sessions · 394,318 users**

![Funnel & Device](images/images02_funnel_device.png)

I reconstructed each session in chronological order, from landing through product listing, product detail, cart, shipping, billing and purchase. The full funnel shows the share of starting sessions that reached each stage. The step view uses only sessions that entered that step as the denominator.

| Question | Finding |
|---|---|
| Where did the most sessions drop out? | 211,640 sessions ended before the product listing. That is 44.8% of all sessions and 48.0% of sessions without a purchase. |
| Where was the drop-off rate highest? | 54.8% of the 210,214 sessions that reached a product detail page did not reach the cart. This step had the smallest device gap at 3.9 percentage points. |
| Where was the device gap largest? | From the product listing to product detail, 84.9% of desktop sessions advanced, compared with 68.2% on mobile. |

I would investigate the product detail page on both devices and separately test whether mobile users encounter friction when opening product details from the listing.

#### Does the device gap persist after adjustment?

Desktop conversion was **8.50%** (27,805 of 327,027 sessions), compared with **3.09%** on mobile (4,508 of 145,844). Because 51,270 users visited more than once, I used a binomial generalized estimating equation (GEE) with a logit link, clustering sessions by user and assuming an exchangeable within-user correlation.

The desktop-to-mobile odds ratio changed from 2.91 to **2.97** after adjustment for calendar month and acquisition channel (95% CI 2.88–3.07, p < .001). This compares purchase odds. Differences in purchase intent or browsing context could still contribute to the association.

The [device notebook](python/01_device_gee_analysis.ipynb) also compares observed conversion rates with marginal predicted probabilities over time.

### 3. Landing page A/B test

![A/B Test](images/images03_ab_test.png)

**19 June – 29 July 2012 · 41 days of overlapping campaign traffic**

I compared sessions that started on the original homepage (`/home`) with those that started on the new landing page (`/lander-1`). A bounce means the session contained exactly one page view. The window follows the observed traffic split. I could not verify the assignment protocol from the session logs.

| Traffic | /home bounces / sessions | /lander-1 bounces / sessions | Difference (pp) | 95% CI (pp) | p-value |
|---|---:|---:|---:|---:|---:|
| All traffic | 1,649 / 3,082 (53.50%) | 1,262 / 2,381 (53.00%) | −0.50 | −3.17 to +2.17 | .713 |
| Nonbrand gsearch | 1,365 / 2,328 (58.63%) | 1,262 / 2,381 (53.00%) | −5.63 | −8.46 to −2.80 | < .001 |

The difference is the bounce rate on `/lander-1` minus the rate on `/home`, in percentage points (pp). The second row is a subset of the first.

#### Why does the result change?

Every session on `/lander-1` came from the nonbrand gsearch campaign. The homepage also received **754 sessions from other traffic**, of which 284 bounced (37.67%). Including those sessions lowered the homepage bounce rate from 58.63% to 53.50%, while the new page stayed at 53.00%.

The all-traffic comparison was inconclusive. Within nonbrand gsearch, the new page recorded about **56 fewer bounces per 1,000 sessions**. I treat this as an exploratory finding because I narrowed the comparison after inspecting the traffic mix. There were no visits to the new page from other sources or campaigns in this sample, so I cannot estimate its performance for those visitors.

#### How reliable is the comparison?

I used a two-sided, pooled two-proportion z-test and an unpooled 95% Wald confidence interval for the difference in bounce rates. These calculations treat sessions as independent. Some visitors returned during the test, so the all-traffic interval and p-value are approximate. The grouped summary contains no visitor IDs to account for repeat visits.

**Recommendation.** Check how visitors were assigned and compare purchases as well as bounces before expanding the rollout. If assignment cannot be verified, run a randomized test within the eligible campaign.

## Data and methods

The Maven Fuzzy Factory dataset from Maven Analytics covers March 2012 to March 2015. The source tables are `website_sessions`, `website_pageviews`, `orders`, `order_items`, `order_item_refunds` and `products`. Some missing acquisition tags are stored as the literal string `NULL`.

- **PostgreSQL** reconstructs session paths, classifies traffic, calculates monthly metrics and prepares the inputs for the statistical analyses. The [Power BI views](sql/powerbi/power_bi_views.sql) supply the report.
- **Python** uses pandas, NumPy, statsmodels and Matplotlib for statistical modelling, uncertainty estimates and plots. The device model uses `converted ~ C(device_type) + C(month) + C(channel)` with repeated sessions grouped by `user_id`.
- **Power BI** uses DAX measures, interactive selectors and Deneb visuals for the monthly trend and device funnel. The traffic selector on the A/B page updates the cards and conclusion while the chart retains both comparisons.

## Reproduce the analysis

The notebooks include saved charts and summary tables. To rerun them, install the dependencies from the repository root.

```bash
python -m pip install jupyterlab pandas numpy statsmodels matplotlib
python -m jupyter lab
```

### Reproduce the device comparison

1. Load the source tables into PostgreSQL and run the [device extraction query](sql/analysis/04_device_model_dataset.sql).
2. Save the session-level result with headers as `data/analysis_sessions.csv`. The notebook uses `user_id`, `created_at`, `device_type`, `channel` and `converted`. Keep this file local.
3. Open the [device notebook](python/01_device_gee_analysis.ipynb) and run all cells. Both models use all 472,871 sessions. The trend chart uses the 35 complete months.

### Reproduce the A/B comparison

Open the [A/B notebook](python/02_ab_test_analysis.ipynb) and run all cells using the [two-row summary](data/ab_test_summary.csv). To regenerate it, run [05_ab_test.sql](sql/analysis/05_ab_test.sql) in PostgreSQL. The first query shows daily traffic by landing page. Save the second result with headers as `data/ab_test_summary.csv`. The nonbrand counts are subsets of the totals.

The [Power BI comparison table](data/Maven-AB-Comparison.csv) contains one row per traffic selection. It includes unique visitor counts, which cannot be recovered from the grouped landing page summary. Neither notebook writes files.

## Repository structure

Only the two aggregate A/B tables are included in `data/`.

```text
maven-fuzzy-factory-analysis/
│
├── README.md
├── .gitignore
│
├── data/
│   ├── ab_test_summary.csv
│   └── Maven-AB-Comparison.csv
│
├── sql/
│   ├── analysis/
│   │   ├── 01_monthly_trends.sql
│   │   ├── 02_channel_analysis.sql
│   │   ├── 03_funnel_analysis.sql
│   │   ├── 04_device_model_dataset.sql
│   │   └── 05_ab_test.sql
│   │
│   └── powerbi/
│       └── power_bi_views.sql
│
├── python/
│   ├── 01_device_gee_analysis.ipynb
│   └── 02_ab_test_analysis.ipynb
│
├── powerbi/
│   ├── maven_dashboard.pbix
│   └── deneb/
│       ├── README.md
│       ├── monthly_trend.json
│       └── device_funnel.json
│
└── images/
    ├── gif01_growth_acquisition_interactive.gif
    ├── images01_growth_acquisition.png
    ├── images02_funnel_device.png
    └── images03_ab_test.png
```

## Limitations and next steps

- Include refunds and advertising costs before comparing channel profitability.
- Test changes to mobile product navigation and the add-to-cart experience. The funnel locates drop-offs but cannot explain why visitors left.
- Confirm the landing page assignment protocol and evaluate purchase conversion before extending the result beyond nonbrand gsearch.
