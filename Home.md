### Data Analytics Power BI project
***
***

## Contents

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#installation-instructions">Installation instructions</a>
    </li>
    <li>
      <a href="#data-sources">Data sources</a>
    </li>
    <li><a href="#database-model">Database model</a></li>
    <li><a href="#table-transformations">Table transformations</a></li>
    <li><a href="#list-of-measures">List of measures</a></li>
    <li><a href="#report-visuals">Report visuals</a>
        <ul>
        <li><a href="#navigation-bar">Navigation bar</a></li>
        <li><a href="#executive-summary">Executive Summary page</a></li>
        <li><a href="#customer-detail">Customer Detail page</a></li>
        <li><a href="#product-detail">Product Detail page</a></li>
        <li><a href="#stores-map">Stores Map page</a></li>
        <li><a href="#stores-drillthrough">Stores Drillthrough page</a></li>
        <li><a href="#stores-tooltip">Stores Tooltip page</a></li>
        </ul>
    </li>
  </ol>
</details>

***
<!-- INSTALLATION INSTRUCTIONS -->
## Installation instructions

Clone the github repostory by running the following command in a terminal.
```
git clone https://github.com/sgrayner/EDA-Manufacturing.git
```

***
<!-- DATA SOURCES -->
## Data sources

- Orders table - Azure SQL Database
- Products table - Imported from csv
- Stores table - Azure blob storage
- Customers table - Imported and combined from csv files in a zip folder

***
<!-- DATABASE MODEL -->
## Database model

![Model view](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Power_BI_model.png)

***
<!-- TABLE TRANSFORMATIONS -->
## Table Transformations

### **Orders table:**

- Removed \[card number\] column to protect customer privacy.
- Split datetime columns into separate date and time columns.
- Removed rows missing an \[order date\] value.


### **Products table:**

- Removed duplicate \[product code\] entries.
- Cleaned the \[weight\] column by splitting numbers and units, replacing blanks and error values and converting all weights to kg using 
```
Weight (kg) = IF(Products[Units] <> "kg", Products[Weight]/1000, Products[Weight])
```

### **Customers table:**

- Combined the \[First Name\] and \[Last Name\] columns together to create the \[Full Name\] column.
- Removed the \[source.name\] column.

### **Stores table:**

- Replaced erroneous values in the \[Region\] column.
- Created new columns named \[Country\] and \[Geography\] using:
```
Country = SWITCH(dim_stores[Country Code], "GB", "United Kingdom", "DE", "Germany", "US", "United States")

Geography = dim_stores[Country Region] & ", " & dim_stores[Country]
```
- Created a geography hierarchy including \[Region\], \[Country\], \[Country Region\]

### **Dates table:**

- Created a date table ranging from the start of the year of the first order to the end of the year of the last shipment using:
``` 
Date = CALENDAR(STARTOFYEAR(Orders[Order Date]), ENDOFYEAR(Orders[Shipping Date]))
```
- Created columns for time measures, using ```MONTH```, ```QUARTER```, ```YEAR```, ```STARTOFMONTH```, ```STARTOFQUARTER```, ```STARTOFYEAR``` and ```WEEKDAY```.
- Created a date hierarchy including \[Start of Year\], \[Start of Quarter\], \[Start of Month\], \[Start of Week\], \[Date\]

***
<!-- LIST OF MEASURES -->
## List of measures

- ```Total Customers = DISTINCTCOUNT(Orders[User ID])```
- ```Total Orders = COUNT(Orders[User ID])```
- ```Total Quantity = SUM(Orders[Product Quantity])```
- ```Total Profit = SUMX(Orders, Orders[Product Quantity] * (RELATED(Products[sale_price]) - RELATED(Products[cost_price])))```
- ```Total Revenue = SUMX(Orders, Orders[Product Quantity] * RELATED(Products[sale_price]))```

- ```Profit YTD = TOTALYTD([Total Profit], 'Dates'[Date])```
- ```Revenue YTD = TOTALYTD([Total Revenue], Dates[Date])```

- ```Profit per Order = [Total Profit]/[Total Orders]```
- ```Revenue per Customer = [Total Revenue]/[Total Customers]```

- ```Product category selection = IF(ISFILTERED(Products[Category]), CONCATENATEX(VALUES(Products[Category]), Products[Category], ", "), "All selected")```
- ```Country selection = IF(ISFILTERED(Stores[Country]), CONCATENATEX(VALUES(Stores[Country]), Stores[Country], ", "), "All selected")```
- ```Country region selection = IF(ISFILTERED(Stores[Country Region]), CONCATENATEX(VALUES(Stores[Country Region]), Stores[Country Region], ", "), "All selected")```

- ```Previous Quarter Orders = CALCULATE([Total Orders], PREVIOUSQUARTER(Dates[Date]))```
- ```Previous Quarter Profit = CALCULATE([Total Profit], PREVIOUSQUARTER(Dates[Date]))```
- ```Previous Quarter Revenue = CALCULATE([Total Revenue], PREVIOUSQUARTER(Dates[Date]))```

- ```Current Quarter Orders = CALCULATE([Total Orders], DATESQTD(Dates[Date]))```
- ```Current Quarter Profits = CALCULATE([Total Profit], DATESQTD(Dates[Date]))```
- ```Current Quarter Revenue = CALCULATE([Total Revenue], DATESQTD(Dates[Date]))```

- ```5% Orders target = 1.05 * [Previous Quarter Orders]```
- ```5% Profit target = 1.05 * [Previous Quarter Profit]```
- ```5% Revenue target = 1.05 * [Previous Quarter Revenue]```

- ```10% Orders target = 1.1 * [Current Quarter Orders]```
- ```10% Profit target = 1.1 * [Current Quarter Profits]```
- ```10% Revenue target = 1.1 * [Current Quarter Revenue]```

- ```
  20% Profit target =
  VAR CurrentYearProfit = [Profit YTD]
  VAR PreviousYearProfit = CALCULATE([Profit YTD], DATEADD(Dates[Date], -1, YEAR))
  RETURN
  IF(ISBLANK(PreviousYearProfit), BLANK(), PreviousYearProfit*1.2)```

- ```
  20% Revenue target = 
  VAR PreviousYearRevenue = CALCULATE([Revenue YTD], SAMEPERIODLASTYEAR(Dates[Date]))
  RETURN
  IF(ISBLANK(PreviousYearRevenue), BLANK(), PreviousYearRevenue*1.2)```

- ```
  Top Revenue Customer Name = 
  CALCULATE(
  VALUES('Customers'[Full Name]),
  TOPN(1, 'Customers', [Revenue per Customer], DESC))```

- ```
  Top Customer Revenue = 
  CALCULATE(
  SUMX('Orders', 'Orders'[Product Quantity] * RELATED('Products'[Sale Price])),
  TOPN(1, 'Customers', [Revenue per Customer], DESC))```

- ```
  Top Customer Orders = 
  CALCULATE(
  COUNT('Orders'[User ID]),
  TOPN(1, 'Customers', [Revenue per Customer], DESC))```

***
<!-- REPORT VISUALS -->
## Report visuals

<!-- NAVIGATION BAR -->
### **Navigation bar**
<img align="right" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Nav_bar.png" alt="Navigation bar" width="400"/>

- Navigation buttons to move between the pages: 'Executive Summary', 'Customer Detail', 'Product Detail' and 'Stores Map'. 
- The 'Product Detail' page contains a filter button which uses bookmark states to bring a filter pane onto the screen to allow the user to filter the page by country and product category. 
- The 'Stores Drillthrough' page which is accessed from the 'Stores Map' page also contains a back button to allow the user to return back to the 'Stores Map' page.

<!-- EXECUTIVE SUMMARY -->
### **Executive Summary**

- Headline card visuals highlighting total revenue, total profit and total customer orders.
- Donut charts breaking down revenue by country and store type.
- Line chart showing total revenue over a time hierarchy. Drill down capabilities through years, quarters and months.
- Bar chart of customer orders by product category.
- Key performance indicators for profit, revenue and customer orders over quarters. With a target of a 5% increase on the previous quarter.
- Table showing top 10 products by quantity sold.
- Interactions adjusted so that the bar chart and the table visuals do not filter the card visuals or KPIs.

<img align="left" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Top10_table_setup.png" alt="Top 10 table setup" width="500"/>
<img align="left" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/KPI_setup.png" alt="KPI setup" width="400"/>
  
<br clear="all"/> <!-- Clears the alignment of images -->
---

![Executive Summary page](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Executive_summary_page.png)

<!-- CUSTOMER DETAIL -->
### **Customer Detail**

- Headline card visuals highlighting the number of unique customers and the average revenue from each customer.
- Donut chart showing the proportions of sales in the United Kingdom, United States and Germany.
- Donut chart showing the numbers of customers purchasing within each product category.
- Line chart showing the number of customers on the y-axis against a time hierarchy on the x-axis. Drill down capabilities through years, quarters and months.
- 10 period forecast added to the line chart.
- Table of top 20 customers by revenue, showing full name, revenue and quantity of products ordered. Data bars added to revenue column.
- Set of three card visual showing the name, revenue and number of orders of the top customer by revenue.
- Data slicer allowing user to scroll through different years.
- Table visual does not filter other visuals.
- Product category donut chart does not filter the line chart.
- Product category donut chart cross filters with the country donut chart.

<img align="left" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Line_chart_setup.png" alt="Line chart setup" width="400"/>
<img align="left" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Table_setup.png" alt="Table setup" width="500"/>

<br clear="all"/> <!-- Clears the alignment of images -->
---

![Customer Detail page](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Customer_detail_page.png)

<!-- PRODUCT DETAIL -->
### **Product Detail**

<img align="right" src="https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Product_slicer_open.png" alt="Product slicer open" width="300"/>

- Gauge visuals showing current quarter performance of customer orders, revenue and profit against a target of a 10% increase from the previous quarter.
- Area chart showing the revenue from the different categories of products over time.
- Table of top 10 products by revenue. Including product description, revenue, number of customers, number of orders and profit per order.
- Scatter graph of total quantity vs profit per item. Points are categorised by product category.
- Created a slicer panel containing slicers for filtering by product category and by country. The panel can be opened and closed by action buttons which operate using bookmarks.
- Added card visuals showing the current category and country filter selected from the slicer panel.
- The scatter graph and table do not filter any other visuals on the page.

<br clear="all"/> <!-- Clears the alignment of images -->
---

![Product Detail page](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Product_detail_page.png)

<!-- STORES MAP -->
### **Stores Map**

- Map visual showing locations of stores. Drill down capabiities through region, country, country region and store code. Year-to-date profit shown as a tooltip for each location.
- Slicer to filter by country. Select all option is enabled.
- Ability to drill through to the **Stores Drillthrough** page showing visuals for the selected country or country region.

![Stores Map page](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Stores_map_visual.png)

<!-- STORES DRILLTHROUGH -->
### **Stores Drillthrough**

- Table of top 5 products by revenue showing product description, year-to-date profit, total orders and total revenue.
- Column chart showing total orders by product category.
- Gauges for year-to-date profit and revenue against a target of a 20% year-on-year increase.
- Card visuals showing the currently selected store and country region the store is located in.

![Stores Drillthrough page](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Stores_drillthrough_page.png)

<!-- STORES TOOLTIP -->
### **Stores tooltip page**

- Gauge visual showing the year-to-date profit for a selected region, country or country region.

![Stores Tooltip](https://github.com/sgrayner/Power-BI-project/blob/main/Report_images/Tooltip_page.png)