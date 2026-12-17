# ShopNest Store Analytics | Power BI

An educational e-commerce business intelligence case study examining sales, delivery performance, payment behavior and regional trends from 2016–2018.

## Project overview

- **Tools:** Power BI, DAX, Power Query
- **Scope:** Nine source tables; eight business questions documented in the analysis report.
- **Status:** Dashboard developed; product-rating visuals and drillthrough remain to be added or verified.

## Key metrics

| Metric | Value |
|---|---:|
| Orders (reported) | 99,441 |
| Order items (verified from supplied CSV) | 112,650 |
| Product sales, excluding freight (verified) | 13,591,643.70 |
| Products (reported) | 32,951 |
| Early orders (reported) | 88,649 |
| Delayed orders (reported) | 7,827 |
| Delay rate (calculated from reported counts) | 7.87% |

## Analysis preview

![Category sales analysis preview](screenshots/01_category_sales.png)

![Payment method analysis preview](screenshots/04_payment_methods.png)

These figures are previews from the supplied analysis report, not verified captures of the final dashboard.

## Business questions

| Analysis | Dashboard status |
|---|---|
| Top product categories by sales | Visual present |
| Delayed orders by category | Visual present |
| Monthly early vs delayed orders | Visual present; drillthrough page absent |
| Payment method usage | Visual present |
| Highest and lowest product ratings | Report preview only |
| State-wise sales | Visual present |
| Quarterly sales | Visual present |
| Yearly revenue | Visual present |

## Modeling and methodology

The model uses orders, order items, products, customers, payments, reviews, sellers, category translation and geolocation, plus a date table and a product-rating table. Power Query prepares the source data. DAX measures calculate sales, distinct orders and delivery metrics; TREATAS transfers category order IDs to the orders table for category-specific delivery calculations.

## Business insights

Health & Beauty leads reported category sales, São Paulo leads regional sales, and credit cards dominate payment usage. Early deliveries outnumber delayed deliveries. See [business insights](reports/business_insights.md) for context and limitations.

## Repository contents

- [DAX measures](dax/measures.md): extracted from the supplied template.
- [Analysis previews](screenshots/): figures from the project report.
- [Data documentation](data/README.md): source tables and access notes.
- [Dashboard setup](dashboard/README.md): instructions and publication limitations.

The original PBIX and PBIT are not included in this public-safe package: the source paths contain personal directory information and the PBIX contains imported data whose redistribution rights have not been confirmed. Power BI Desktop is required to refresh and validate the original dashboard.

## Author

Nitesh Dubey | [LinkedIn](https://www.linkedin.com/in/niteshdubey0/)
