# FNP Sales Analysis

**Author:** Gokulraj J  
**Project Domain:** Sales Analytics | Business Intelligence  
**Primary Tool:** Microsoft Excel  
**Project Type:** End-to-End Data Analytics

---

## 1. Business Problem

FNP needs visibility into sales performance, revenue generation, customer purchasing behaviour, product demand, and geographical order distribution. Raw sales records alone do not immediately explain which occasions and product categories generate the most revenue, when customers place orders, which products perform best, or where order volumes are concentrated.

This project analyzes sales data to answer the following business questions:

- What are the overall order volume and revenue?
- Which occasions and product categories generate the highest revenue?
- How does revenue vary by month and order hour?
- Which five products generate the most revenue?
- Which cities have the highest order volume?
- What is the average customer spending?
- What is the displayed order-to-delivery time KPI?

**Objective:** Prepare and analyze the sales data, identify meaningful performance patterns, and communicate the findings through an interactive Excel dashboard.

## 2. About the Data

The project uses sales-related data containing business attributes associated with orders, customers, products and product categories, revenue, order and delivery dates, occasions, and geographical information.

The analysis covers **1,000 orders** and **₹35,20,984 in total revenue**, according to the project dashboard and analysis.

### Data analytics workflow

1. **Data identification** – identified relevant datasets and business fields required for analysis.
2. **Data profiling** – examined dataset structure, column names, data types, formats, available attributes, and data consistency.
3. **Data cleaning** – prepared the dataset by addressing data-quality issues identified during profiling.
4. **Data transformation** – organized the data into a suitable format for analysis and reporting.
5. **Data modelling** – organized prepared data and structured the required relationships and analytical fields.
6. **Data visualization** – developed an interactive dashboard using KPI cards, charts, and filters.

> The project notes describe cleaning, transformation, and modelling at a high level, but do not specify every individual operation, table name, or relationship cardinality. Those details are not assumed here.

## 3. Tools and Technologies

| Tool / Area | Purpose |
|---|---|
| Microsoft Excel | Data analysis and spreadsheet management |
| Excel data preparation | Data identification, profiling, cleaning, and transformation |
| Excel data modelling | Organizing data for analysis and reporting |
| Excel visualization | Charts, KPI representations, and interactive dashboard |

## 4. Analysis Performed and Results

### 4.1 Overall business KPIs

| KPI | Result |
|---|---:|
| Total Orders | 1,000 |
| Total Revenue | ₹35,20,984.00 |
| Order-to-Delivery Time | 5.53 |
| Average Customer Spending | ₹3,520.98 |

- **Total Orders:** Number of orders recorded in the dataset.
- **Total Revenue:** Overall revenue generated through sales.
- **Order-to-Delivery Time:** The metric displayed in the dashboard. Its unit should be confirmed before describing it as days or another unit.
- **Average Customer Spending:** Average spending value displayed in the dashboard.

### 4.2 Revenue by Occasion

Occasions analyzed: Anniversary, Birthday, Diwali, Holi, Raksha Bandhan, and Valentine's Day.

**Findings:**
- Anniversary is the highest revenue-generating individual occasion, at approximately **₹6.7 lakh**.
- Raksha Bandhan contributes approximately **₹6.3 lakh**.
- Holi generates approximately **₹5.7 lakh**.
- Birthday and Valentine's Day contribute comparatively lower revenue.

**Business implication:** Anniversary, Raksha Bandhan, and Holi are important revenue-generating occasions. Seasonal campaigns, promotional offers, and inventory planning can be aligned with these occasions.

### 4.3 Revenue by Product Category

Categories analyzed: Colors, Sweets, Cake, Soft Toys, Plants, Raksha Bandhan, and Mugs.

**Findings:**
- Colors is the leading category, contributing approximately **₹10 lakh**.
- Sweets contributes approximately **₹7.3 lakh**.
- Soft Toys contributes approximately **₹7.3 lakh**.
- Cake contributes approximately **₹3.2 lakh**.
- Plants, Raksha Bandhan products, and Mugs contribute comparatively lower revenue.

**Business implication:** Colors, Sweets, and Soft Toys are major revenue contributors. Product availability and promotional planning can prioritize these categories while reviewing opportunities for lower-performing categories.

### 4.4 Revenue by Order Hour

Hourly revenue analysis was used to understand how purchasing activity changes throughout the day.

**Findings:**
- Revenue fluctuates across different hours.
- Around **8 AM** records the highest revenue, at approximately **₹2.25 lakh**.
- Another noticeable peak occurs around **1 AM**.
- Revenue varies throughout the remaining hours.

**Business implication:** Hourly purchasing patterns can help identify periods for promotional campaigns, customer engagement, and operational planning.

### 4.5 Revenue by Month

**Findings:**
- August records the highest monthly revenue, at approximately **₹7.3 lakh**.
- February follows with approximately **₹7 lakh**.
- March contributes approximately **₹5.1 lakh**.
- November generates approximately **₹4.4 lakh**.
- Other months record comparatively lower revenue.

**Business implication:** Monthly trends can support marketing budget allocation, sales planning, and inventory management around stronger periods.

### 4.6 Top Five Products by Revenue

1. Magnam Set
2. Quia Gift
3. Dolores Gift
4. Harum Pack
5. Deserunt Box

**Finding:** Magnam Set leads the top five products with approximately **₹1.2 lakh** in revenue.

**Business implication:** High-revenue products can be considered in inventory planning, product promotions, and sales strategy.

### 4.7 Top Ten Cities by Orders

**Findings:**
- Imphal records the highest order volume, with approximately **29 orders**.
- Dhanbad follows with approximately **28 orders**.
- Kannur contributes approximately **27 orders**.
- Haridwar records approximately **24 orders**.
- Other cities demonstrate varying levels of order volume.

**Business implication:** City-level order distribution can help identify stronger geographical markets and potential opportunities for regional marketing and customer acquisition.

## 5. Interactive Dashboard

The Excel dashboard brings together the main sales KPIs and analysis views.

### Dashboard Preview

![FNP Sales Analysis Dashboard](./Dashboard/Fnp_Sales_Analysis_Dashboard.png)### Interactive Filters

- **Order Date Filter:** Explore sales performance across selected order dates and periods.
- **Delivery Date Filter:** Examine orders across different delivery periods.
- **Occasion Filter:** Explore All Occasions, Anniversary, Birthday, Diwali, Holi, Raksha Bandhan, and Valentine's Day.

### Dashboard Analysis Areas

- Overall orders and revenue
- Order-to-delivery time
- Average customer spending
- Revenue by occasion
- Revenue by product category
- Revenue by order hour
- Monthly revenue
- Top five products by revenue
- Top ten cities by order volume

## 6. Business Recommendations

1. **Seasonal marketing:** Prioritize campaigns around Anniversary, Raksha Bandhan, and Holi.
2. **Product optimization:** Focus on high-revenue categories such as Colors, Sweets, and Soft Toys while reviewing lower-performing categories.
3. **Inventory planning:** Maintain availability of top revenue-generating products during periods of higher demand.
4. **Time-based promotions:** Use hourly revenue patterns to identify suitable periods for customer engagement.
5. **Regional marketing:** Explore opportunities in cities with higher order volumes, including Imphal, Dhanbad, and Kannur.
6. **Delivery performance:** Monitor the order-to-delivery time KPI and investigate opportunities to improve operational efficiency and customer satisfaction.

These are recommendations based on descriptive patterns; their impact would need to be tested using further business data.

## 7. Limitations and Considerations

1. **Descriptive analysis:** The project identifies sales patterns and differences but does not establish the causes behind them.
2. **Order-to-delivery unit:** The dashboard displays 5.53, but the measurement unit is not specified in the project notes. Confirm the unit before presenting it as days.
3. **Data preparation detail:** The project notes describe cleaning and transformation at a high level but do not list every individual rule or operation.
4. **Data model detail:** The supplied notes mention data modelling but do not provide the table schema, relationship diagram, or cardinality details.
5. **No predictive modelling:** The documented analysis focuses on historical performance and does not include forecasting or predictive modelling.
6. **Rounded figures:** Several occasion, category, hourly, monthly, product, and city values are approximate. Refer to the workbook for exact values and confirm active filters before reporting them.
7. **Recommendation scope:** Recommendations are opportunities suggested by observed patterns, not measured outcomes from implemented business changes.

## 8. Project Outcomes

This project provided experience across the data analytics lifecycle, from data identification and profiling to cleaning, transformation, modelling, analysis, and visualization.

The project work included:
- Understanding overall sales and revenue performance.
- Identifying high-performing occasions and product categories.
- Examining monthly and hourly revenue patterns.
- Identifying top revenue-generating products.
- Analyzing geographical order distribution.
- Presenting business metrics through an interactive dashboard.
- Translating analytical findings into practical business recommendations.

## 9. Repository Structure

```text
FNP-Sales-Analysis/
│
├── README.md
│
├── Datasets/
│   └── README.md
│
├── Excel_Analysis_/
│   └── README.md
│
└── Dashboard/
    ├── README.md
    └── FNP_Sales_Analysis_Dashboard.png
```

The dashboard image path above is the expected filename for the preview. If your uploaded screenshot has a different filename, update the Markdown image path to match it exactly. Add the Excel workbook and source datasets to their respective folders if they are intended to be shared.

## 10. Conclusion

The FNP Sales Analysis project demonstrates how sales data can be prepared, analyzed, and presented to generate business insights. The analysis provides visibility into revenue performance across occasions, product categories, time periods, products, and cities.

The interactive Excel dashboard consolidates these findings to support sales monitoring, inventory planning, seasonal marketing, and further business investigation.

---

## Author

**Gokul Raj J**  
*Aspiring Data Analyst*

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gokuluthash/)
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gokuluthash)
[![Email](https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gokuluthash@gmail.com)

**Domain:** Sales Analytics | Business Intelligence  
**Primary Tool:** Microsoft Excel
