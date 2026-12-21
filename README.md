# AdventureWorks-Sales-Performance-Dashboard-Power-BI
A 2-page interactive Power BI report analysing AdventureWorks sales for January to June 2017: revenue trends, country and product performance, and customer profitability.

# AdventureWorks Sales Dashboard (Power BI)

An interactive two-page Power BI report analysing AdventureWorks sales data for
January to June 2017. It covers overall sales performance, product
contribution, and customer behaviour, using a purple-themed design and a set of
custom DAX measures.

## Objectives

- Track key sales KPIs: revenue, profit, cost, quantity, orders and customers
- Monitor month-over-month trends and growth
- Identify top-performing products and categories
- Understand customer contribution to revenue

## Report Pages

**1. Sales Performance 2017**
- KPI cards: Total Revenue, Total Profit, Profit %, Total Orders, Total Quantity
- Monthly revenue trend with MoM change and growth %
- Time intelligence: Revenue MTD, QTD and YTD
- [Add: any territory/region visuals you included]

**2. Product and Customer Insights**
- Product ranking by revenue
- Revenue contribution by product / subcategory
- Customer analysis: total customers and revenue share
- [Add: slicers or filters used]

## Data Model

Star schema built around the `Sales_2017` fact table.

| Table | Type | Purpose |
|---|---|---|
| Sales_2017 | Fact | Order-level sales transactions |
| AdventureWorks_Calendar | Dimension | Date table for time intelligence |
| Customers | Dimension | Customer details |
| Products | Dimension | Product details |
| Product_Subcateg | Dimension | Product subcategory hierarchy |
| Territories | Dimension | Sales regions |

## DAX Measures

| Measure | Description |
|---|---|
| Total Revenue | Sum of sales revenue |
| Total Cost | Sum of product cost |
| Total Profit | Revenue minus cost |
| Profit % | Profit divided by revenue |
| Total Quantity | Units sold |
| Total Orders | Distinct count of orders |
| Total Customers | Distinct count of customers |
| Total Line Items | Count of order lines |
| Revenue MTD / QTD / YTD | Time-intelligence revenue totals |
| Previous Month Revenue | Revenue of the prior month |
| MoM Revenue Change | Difference vs. previous month |
| MoM Revenue Growth % | Percentage growth vs. previous month |
| Product Rank by Revenue | Ranking of products by revenue |
| Revenue Contribution | Share of total revenue |

## Key Insights
- ▪️Generated 9.19M in revenue and 3.89M in profit at a 42.34% margin.
- ▪️Monthly revenue grew about 44%, from 1.27M in January to 1.83M in June.
- ▪️Accessories such as Tires and Tubes and Gloves had the highest margins but very low revenue, which suggests room to grow.

## Tools and Skills

- Power BI Desktop
- DAX (measures, time intelligence, ranking)
- Data modelling (star schema)
- Data cleaning and transformation (Power Query)
- Dashboard design and custom theming

## Repository Structure

```
├── AdventureWorks_Sales_Dashboard.pbix
├── screenshots/
│   ├── page1-sales-performance.png
│   └── page2-product-customer-insights.png
├── data/                  # cleaned dataset files (if sharing)
└── README.md
```

## How to Use

1. Download the `.pbix` file.
2. Open it in Power BI Desktop (free).
3. Explore the pages and use slicers to filter the data.

## Notes

- Data covers January to June 2017.
- Dataset: Microsoft AdventureWorks sample data.

## Author

**Priyadharshini M Name]**
Aspiring Data Analyst | Power BI | SQL | Python | Excel
www.linkedin.com/in/priyadharshini-m-a68059377

