# Pizza Sales Analysis Dashboard

An analysis of about 21,000 pizza orders: the main KPIs, the busiest hours, and how sales change over the week and the year. The KPIs are calculated in SQL and shown in a Tableau dashboard.

## Dataset

The Pizza Sales dataset from Kaggle, about 21,000 orders of transaction data. It isn't included here because of its size and licence.

## Tools

- SQL (MySQL/PostgreSQL)
- Tableau
- Excel, for a first look at the data

## What I did

1. Set up a normalized SQL schema for the transactions
2. Wrote views and aggregations to calculate the KPIs
3. Built an interactive Tableau dashboard
4. Looked at peak hours, weekend sales and what drives revenue
5. Turned the findings into recommendations

## Findings

- Weekend revenue is about 19% higher
- Calculating the KPIs in SQL cut the manual work by about 85%
- Upselling larger sizes and small pricing changes could raise revenue by a projected 12-15%

## Limitations

- No customer-level data
- Historical data only
- The revenue increase is a projection, not a result

## Next steps

- Customer segmentation
- Effect of promotions
- A/B tests for pricing
