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
      <a href="#getting-started">Data sources</a>
    </li>
    <li><a href="#usage">Database model image</a></li>
    <li><a href="#roadmap">Table transformations</a></li>
    <li><a href="#contributing">List of measures</a></li>
    <li><a href="#license">Visualisation settings</a>
        <ul>
        <li><a href="#built-with">Navigation bar</a></li>
        <li><a href="#built-with">Executive Summary page</a></li>
        <li><a href="#built-with">Customer Detail page</a></li>
        <li><a href="#built-with">Product Detail page</a></li>
        <li><a href="#built-with">Stores Map page</a></li>
        <li><a href="#built-with">Stores Drillthrough page</a></li>
        </ul>
    </li>
  </ol>
</details>

<!-- INSTALLATION INSTRUCTIONS -->
## Installation instructions

Clone the github repostory by running the following command in a terminal.
```
git clone https://github.com/sgrayner/EDA-Manufacturing.git
```

<!-- DATA SOURCES -->
## Data sources

- Orders table - Azure SQL Database
- Products table - Imported from csv
- Stores table - Azure blob storage
- Customers table - Imported and combined from csv files in a zip folder

<!-- DATABASE MODEL -->
## Database model
![Power BI model](Power_BI_model.png)

<!-- TABLE TRANSFORMATIONS -->
## Table Transformations

**Orders table:**

- Removed \[card number\] column to protect customer privacy.
- Split datetime columns into separate date and time columns.
- Removed rows missing an \[order date\] value.


**Products table:**

- Removed duplicate \[product code\] entries.
- Cleaned the \[weight\] column by splitting numbers and units, replacing blanks and error values and converting all weights to kg using 
```
Weight (kg) = IF(Products[Units] <> "kg", Products[Weight]/1000, Products[Weight])
```

**Customers table:**

- Combined the \[First Name\] and \[Last Name\] columns together to create the \[Full Name\] column.
- Removed the \[source.name\] column.

**Stores table:***

- Replaced erroneous values in the \[Region\] column.
- Created new columns named \[Country\] and \[Geography\] using:
```
Country = SWITCH(dim_stores[Country Code], "GB", "United Kingdom", "DE", "Germany", "US", "United States")

Geography = dim_stores[Country Region] & ", " & dim_stores[Country]
```
- Created a geography hierarchy including \[Region\], \[Country\], \[Country Region\]

**Dates table:**

- Created a date table ranging from the start of the year of the first order to the end of the year of the last shipment using:
``` 
Date = CALENDAR(STARTOFYEAR(Orders[Order Date]), ENDOFYEAR(Orders[Shipping Date]))
```
- Created columns for time measures, using ```MONTH```, ```QUARTER```, ```YEAR```, ```STARTOFMONTH```, ```STARTOFQUARTER```, ```STARTOFYEAR``` and ```WEEKDAY```.
- Created a date hierarchy including \[Start of Year\], \[Start of Quarter\], \[Start of Month\], \[Start of Week\], \[Date\]

<!-- LIST OF MEASURES AND CALCULATED COLUMNS -->
## List of measures and calculated columns

- ```Total Customers = DISTINCTCOUNT(Orders[User ID])```
- ```Total Orders = COUNT(Orders[Order Time])```
- ```Total Quantity = SUM(Orders[Product Quantity])```
- ```Total Profit = SUMX(Orders, Orders[Product Quantity] * (RELATED(Products[sale_price]) - RELATED(Products[cost_price])))```
- ```Total Revenue = SUMX(Orders, Orders[Product Quantity] * RELATED(Products[sale_price]))```


- ```Profit YTD = CALCULATE([Total Profit], Dates[Year] == YEAR(TODAY()))```
- ```Revenue YTD = CALCULATE([Total Revenue], Dates[Year] == YEAR(TODAY()))```

- ```Profit per Order = [Total Profit]/[Total Orders]```
- ```Revenue per Customer = [Total Revenue] / [Total Customers]```


- ```Product category selection = IF(ISFILTERED(Products[category]), CONCATENATEX(VALUES(Products[category]), Products[category], ", "), "All selected")```
- ```Country selection = IF(ISFILTERED(dim_stores[country]), CONCATENATEX(VALUES(dim_stores[country]), dim_stores[country], ", "), "All selected")```


- ```Previous Quarter Orders = CALCULATE([Total Orders], PREVIOUSQUARTER(Dates[Date]))```
- ```Previous Quarter Profit = CALCULATE([Total Profit], PREVIOUSQUARTER(Dates[Date]))```
- ```Previous Quarter Revenue = CALCULATE([Total Revenue], PREVIOUSQUARTER(Dates[Date]))```


- ```Current Quarter Orders = CALCULATE([Total Orders], DATESINPERIOD(Dates[Date], STARTOFQUARTER(Dates[Date]), 1, QUARTER))```
- ```Current Quarter Profits = CALCULATE([Total Profit], DATESINPERIOD(Dates[Date], STARTOFQUARTER(Dates[Date]), 1, QUARTER))```
- ```Current Quarter Revenue = CALCULATE([Total Revenue], DATESINPERIOD(Dates[Date], STARTOFQUARTER(Dates[Date]), 1, QUARTER))```


- ```5% Orders target = 1.05 * [Previous Quarter Orders]```
- ```5% Profit target = 1.05 * [Previous Quarter Profit]```
- ```5% Revenue target = 1.05 * [Previous Quarter Revenue]```


- ```10% Orders target = 1.1 * [Current Quarter Orders]```
- ```10% Profit target = 1.1 * [Current Quarter Profits]```
- ```10% Revenue target = 1.1 * [Current Quarter Revenue]```

- ```20% Profit target =
  VAR CurrentYearProfit = [Profit YTD]
  VAR PreviousYearProfit = CALCULATE([Profit YTD], DATEADD(Dates[Date], -1, YEAR))
  VAR TargetGrowth = 0.2
  RETURN
  IF(ISBLANK(PreviousYearProfit), BLANK(), PreviousYearProfit * (1 + TargetGrowth))```

- ```20% Revenue target =