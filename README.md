# Sales & Revenue Analysis Dashboard
**Thiranex Data Analytics Internship | Task 01**

## Purpose
An interactive retail sales report for monitoring revenue, profit, product performance, regional demand and customer segments. The dataset is **synthetic practice data**, generated with seed 42; it is not actual retailer or customer records. All currency is in Indian rupees (INR). One row represents one order of one product.

## Open in Power BI Desktop
1. Extract the complete ZIP to a short local path, keeping Sales.Report and Sales.SemanticModel next to Sales.pbip.
2. Use a recent Windows Power BI Desktop version with Power BI project (PBIP) and enhanced report format (PBIR) support.
3. Open **Sales.pbip** (or Sales.Report/definition.pbir).
4. Select Home > Refresh. The Power Query source includes the complete compressed raw CSV; no machine-specific data path is needed.
5. Review the report and check the measure values below. Save As a .pbix if desired. The generated project has not been run in Power BI Desktop in this Linux workspace; the previews are independently generated design previews, not native screenshots.
6. The provided Ocean_Slate_Theme.json and Background_1/2/3.png can also be imported manually via View > Browse for themes and Canvas background if desired.

## Data preparation
- Imported 10,090 raw rows (14 columns).
- Trimmed whitespace in text fields; removed 60 duplicate order IDs and 30 invalid zero-quantity rows.
- Applied numeric and date types; validated quantity, price, cost and discount.
- Computed order month, gross sales, discount amount, net revenue, cost of goods and gross profit.
- Final: 10,000 orders, 20 columns, unique order ID and no missing values.
- Power_Query_M.txt contains an external-CSV version of the same transformation. Edit its sample pathname before using it separately.

## Report pages
1. Executive Overview – five KPIs, monthly revenue trend, category mix, region and channel.
2. Product Performance – revenue/profit/discount KPIs, product ranking, category profit and units sold.
3. Customer & Region – customer KPIs, revenue by city, segment mix and payment method orders.
Each page includes three slicers to interact with the native visuals.

## Verified source-data totals
- Net revenue: ₹113,870,516.80
- Gross profit: ₹28,884,016.80
- Gross profit margin: 25.37%
- Orders: 10,000; units: 15,662; distinct customers: 3,143
- Highest-revenue product: Laptop (₹41,219,001)
- Highest-revenue region: South (₹43,181,442)
- Peak revenue month: 2025-11 (₹13,518,431)

These are findings for the synthetic dataset, not claims about a real business.

## DAX and KPI logic
Gross sales = quantity × unit price. Net revenue = gross sales − discount. Gross profit = net revenue − cost of goods. Profit margin = gross profit / net revenue. Average order value = net revenue / distinct orders. Crore = 10 million INR; lakh = 100,000 INR.

## GitHub submission
After validating the report in Desktop, create a public repository named Sales-Revenue-Analysis-Dashboard (or a private repo with reviewer access). Upload all extracted project contents and, optionally, your saved PBIX. Open the repository link in a signed-out browser to ensure it is accessible, then paste the real link into the Thiranex submission form and submit for review.

## References
Microsoft Learn: https://learn.microsoft.com/power-bi/developer/projects/projects-overview
Enhanced report format: https://learn.microsoft.com/power-bi/developer/projects/projects-report
