# E-commerce Sales Dashboard (Power BI)

Power BI dashboard analysing real transactional e-commerce data (UK retailer, 2010–2011) to identify key revenue drivers, customer behaviour, and seasonality.

## Dashboard Preview
![Dashboard](screenshots/dashboard_overview.jpg)

## Dataset
Source: Kaggle – E-Commerce Data (“Online Retail”, UCI Machine Learning Repository mirror).  
(Transactions: 01/12/2010–09/12/2011)

## Key Metrics (DAX)
- **Total Revenue** = SUMX( data, data[Quantity] * data[UnitPrice] )
- **Orders** = DISTINCTCOUNT( data[InvoiceNo] )
- **Customers** = DISTINCTCOUNT( data[CustomerID] )
- **Average Order Value (AOV)** = DIVIDE( [Total Revenue], [Orders] )

## Key Insights (what the dashboard answers)
- Which products generate the highest revenue?
- Which countries drive revenue (and how trends change over time)?
- How revenue changes month-to-month (seasonality)?
- Who are the top customers by revenue?

## How to Open
Download `ecommerce_dashboard.pbix` and open in **Power BI Desktop**.
