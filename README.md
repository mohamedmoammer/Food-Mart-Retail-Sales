# Food Mart Retail Sales Analysis

A retail sales dashboard built in Excel over the FoodMart sample dataset: $1.75M net sales, 269,720 transactions and 8,842 customers across stores in the US, Mexico and Canada, with a 0.99% return rate.

## What is in this repo

- `Food Mart retail Sales.xlsx`, the workbook with the data model, pivot tables, slicers, charts and four dashboard sheets.
- `images/`, four screenshots of the sheets.

## How it is built

Everything here is Microsoft Excel. There is no Power BI file in this repo.

- **Power Query** loads the tables: Customers, Products, Region, Returns, Stores, Sales, and a Calendar table.
- The workbook's **data model** holds those tables with the relationships between them, and the measures the dashboards use (Gross Sales, Net Sales Amount, Net Cost, Net Profit, Profit Margin %, Return Rate, Returns, Returned Cost, Average Selling Price, Distinct Count of customer_id) are DAX measures on that model.
- The dashboards are **PivotTables and PivotCharts** driven by three slicers: calendar year, month, and store country.

## Data

FoodMart is a sample retail dataset rather than a real retailer. The workbook covers two calendar years; the Year slicer shows 1997 and 1998.

## The four sheets

- **Main Dashboard.** KPI strip, then sales by age, education, marital status and gender, the top 10 customers, net sales against net profit by customer type and by month, and return rate by month.
- **Regions.** Net sales against net profit by country and by city, with the store table behind them.
- **Products & Returns.** Returns amount, return cost and return rate, top 10 brands, the brands and products with the most returns, the top 10 stores, and monthly sales against profit.
- **Pivots.** The pivot tables that feed the charts.

## Screenshots

These are direct captures of the Excel sheets, so the spreadsheet frame (row numbers, column letters, the name box) and the slicer panels are visible in them.

### Main Dashboard

![Main Dashboard](images/Screenshot%202026-07-16%20083335.png)

The KPI strip: gross sales $1,764,546, net sales $1,747,114, net profit $1,042,424, profit margin 59.67%, return rate 0.99%, 8,842 customers, average selling price $2.12, 269,720 transactions. Below it, sales by age, education, marital status and gender, the top 10 customers by spend, net sales against net profit by customer type and by month, and return rate by month. The three slicers on the left filter by year (1997, 1998), month and country.

### Regions

![Regions](images/Screenshot%202026-07-16%20083352.png)

Net sales against net profit by country and for the top 10 cities, then the store table behind them: 23 cities, grand totals of $1,747,114 net sales, $1,042,424 net profit and 8,842 customers.

### Products & Returns

![Products & Returns](images/Screenshot%202026-07-16%20083406.png)

Returns of $17,432 at a cost of $7,038, a 0.99% return rate. Top 10 brands by net sales, the brands and products with the highest returns, the top 10 stores, and monthly net sales against net profit.

### Data model

![Data model](images/Screenshot%202026-07-16%20083513.png)

The Excel data model diagram: seven tables (Customers, Sales, Stores, Products, Region, Calendar, Returns) and the one-to-many relationships between them.

## Key findings

Every figure below is visible in the screenshots above or in the workbook's pivot tables.

- **The margin is 59.7%.** Net sales of $1,747,114 against a cost of $704,690 leaves $1,042,424. That is a gross margin, not a net one: no operating costs are deducted anywhere in the workbook. See the note on naming below.
- **The US is two thirds of the business.** Net sales of $1,166,578 in the USA, $473,993 in Mexico, $106,543 in Canada.
- **No single store carries the result.** Store 13 in Salem, Oregon leads at $168,827 net sales and $100,774 profit, but the tenth store still does $86,676.
- **Regular customers drive volume, Elite customers add no extra margin.** Regular customers are $1,577,905 of net sales, 90% of the total, against $151,777 for Elite, and both sit at the same 59.7% margin.
- **December is the peak month.** Sales hold flat from January to October at an average of $140,626, then rise 18% in November to $165,441 and 25% in December to $175,409. Net profit follows the same shape and peaks at $104,655 in December.
- **Returns are small.** $17,432 of returns against $1,764,546 of gross sales is 0.99%, at a cost of $7,038. Hermanos ($634) and Horatio ($551) carry the largest share of returns by brand.
- **The 35 to 55 group is the core.** Customers aged 35 to 45 ($248,220) and 45 to 55 ($241,518) together make up 28% of net sales. The 75 to 80 group is the smallest at $109,780.
- **Gender is close to even.** Female customers $874,294 against male $855,387.

## One definition to fix

The measure called **Net Profit** is gross profit. It is net sales minus cost of goods sold, with nothing deducted for operating costs, so the 59.67% "Profit Margin" is a gross margin. Renaming it to Gross Profit, or adding operating costs and subtracting them to produce a true net figure, would make the label match the arithmetic.

## A Power BI version

A Power BI version of this analysis is available on request.
