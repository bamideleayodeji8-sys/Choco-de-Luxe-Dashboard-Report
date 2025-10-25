# Choco-de-Luxe-Dashboard-Report
This report delivers a detailed examination of Choco de-Luxe sales and delivery performance across Europe, uncovering trend in regional sales, channel efficiency, staff contributions, and product profitability using Ms Excel.

# Table of Content
   1. Introduction
   2. Data Preparation
   3. Tools used
   4. Understanding the datset
   5. Visualisation
   6. Key Findings
   7. Conclusion and Recommendations

# Introduction
  The sales dashboard provides a comprehensive view of Choco deluxe overall sales performance customer segmentation, and product trend. key metrics such as total sales, average sales value, and sales by region, customer, and product are highlighted. The data suggests that while overall sales are strong there are opportunities to optimize performance across product lines, region, and customer categories.

# Data Preparation
  This project analyzes chocolate sales performance across multiple dimensions — location, sales channel, salesperson, and product characteristics — to generate business insights such as channel effectiveness, location performance, salesperson productivity, and product profitability.
All datasets were merged into a single integrated fact table in Excel using unique identifiers as key columns.
All tables were merged using Excel’s Power Query merge functions based on their unique identifiers:

|Relationship|	Key Used|	Description|
|------------|----------|------------|
|Sales Fact ↔ LocationDim|	LocationID|	Adds country, city, and region details for each transaction|
|Sales Fact ↔ SalesPersonDim|	SalesPersonID|	Adds salesperson details for performance tracking|
|Sales Fact ↔ ProductD|	ProductID|	Adds product attributes and cost/price details|

# Tools Used
  1. Excel -For initaial data prtocessing, formula and structuring
  2. Power query - for merging and transfoirming data effenciency
  3. Excel - for visualsation, trend snalysids and generate insights
    
# Understanding the dataset
  This dataset represents chocolate product sales across different locations, sales channels, and salespersons.
It helps analyze performance, profitability, and demand patterns.
Main Tables and Roles:
  •	Sales Fact Table: Records each transaction — date, salesperson, location, product, boxes shipped, sales channel, and delivery status.
  •	Location Table: Adds country, city, and region details.
  •	SalesPerson Table: Contains salesperson names, emails, and hire dates.
  •	Product Table: Provides product names, categories, cocoa content, cost, price, and organic labels.

Key steps:
  •	Removed duplicates and filled missing values.
  •	Standardized text fields (e.g., delivery status, sales channels).
  •	Converted dates to YYYY-MM-DD format.
  •	Created calculated columns such as:
      o	Total Sales = Boxes Shipped × Price per box
      o	Profit = Total Sales – Total Cost
      o	Profit Margin (%) = (Profit / Total Sales) × 100
      o	Delivery Success Flag = IF(Delivery Status="Completed",1,0)

The final dataset, Chocolate_Sales, combines sales, location, product, and salesperson information for analysis.

Insights Derived:
  •	Location and channel performance
  •	Salesperson productivity vs. €100,000 target
  •	Product and category profitability
  •	Organic vs. non-organic product demand

# Visualisation
Screenshoot  of dashboard
![Dashboard Preview](https://github.com/bamideleayodeji8-sys/Choco-de-Luxe-Dashboard-Report/blob/main/Excel%20Dashboard.png)

# Key Findings
  1. Overall Performance:
     a. Total sales: The company achieved strong sales figures 
     b. Average sales Value: An average sales per transaction is maintained, indicating good customer purchasing power.
  2. Top performance Customers:
     A few key customers (e.g. Robin Erik, Nilsson, Whitely). contribute significantly to sales volume heavy reliance on top customers indicate concentration risk meaning if any of these customers reduce orders total sales could be impacted.
  3. Geographic Performance:
     Specific region like north America or Europe depending on the filter selection show stronger demand compared to underperforming areas.
  4. Monthly and Yearly Trends:
     The lines chart shows a seasonal trend in sales with peaks around certain months possibly festive period like December, this highlights the need for seasonal inventory planning and target campaigns ahead of high demand periods.

# Conclusion
  Choco deluxe maintains a strong sales performance driven by a handful high value customers and strong products. However, opportunities exist to diversify customer concentration, expand underperforming regions and optimize product mix. with strategic customer engagement target marketing and seasonal planning Choco deluxe can strengthen it market position and unlock further growth.

#  Recommendations
  1. Customer Management and growth: Develop a customer locality program for top customer to maintain strong relationships broaden customer base to reduce over dependence on handful of large buyers. 
  2. Geographic Expansion: Strengthen marketing campaigns to a region with a lower sales performance.
  3. Product Strategy: Focus on best selling products and ensure consistent availability consider phasing out underperforming skuas or rebranding them with new promotion.

  By Ayodeji Bamidele  
