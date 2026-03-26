# SwiftRoute Logistics – Power BI Dashboard

## Project Overview
This project is an end-to-end **Power BI Logistics Dashboard** built to analyze and monitor the operational performance of a logistics company. The dashboard helps management and operations teams track delivery efficiency, identify delays, and improve overall service quality using data-driven insights.

The solution focuses on **orders, hubs, drivers, and vehicles**, converting raw operational data into clear and actionable insights.

---

## Business Objective
The main objective of this project is to:
- Monitor delivery performance and delays
- Track on-time delivery rate and average delivery time
- Analyze hub capacity utilization and efficiency
- Evaluate driver performance and delay contribution
- Monitor vehicle reliability and breakdown patterns

This dashboard enables faster decision-making and helps reduce operational bottlenecks.

---

## Datasets Used
The project uses multiple logistics-related datasets:

- **Orders**: Order dates, delivery dates, delay indicators, delivery time, customer satisfaction score, hub, driver, and vehicle details
- **Hubs**: Hub names and processing capacity
- **Drivers**: Driver experience, ratings, employment details, and hire date
- **Vehicles**: Vehicle model, status, purchase date, and breakdown count

Orders data acts as the **central fact table**, connected with hubs, drivers, and vehicles.

---

## Data Cleaning & Transformation (Power Query)
The following steps were performed in Power Query:
- Removed duplicate and irrelevant records
- Fixed data types for date, numeric, and categorical columns
- Handled missing values in delivery time and ratings
- Created calculated columns for delay flags and experience buckets
- Standardized column names for consistent modeling

These steps ensured clean and analysis-ready data.

---

## Data Modeling
- Implemented a **Star Schema**
- Orders table used as the fact table
- Hubs, Drivers, and Vehicles used as dimension tables
- Proper relationships created to support accurate filtering and analysis

---

## Key KPIs & Metrics
- Total Orders
- On-Time Delivery Rate (%)
- Month-over-Month Order Growth
- Average Delivery Time (Hours)
- Customer Satisfaction Score (CSAT)
- Orders Processed vs Hub Capacity
- Driver Delay Count
- Vehicle Breakdown Count

These KPIs focus on delivery efficiency, reliability, and customer experience.

---

## DAX Measures
DAX was used to:
- Calculate total and delayed orders
- Compute on-time delivery percentage
- Perform month-over-month comparisons
- Calculate average delivery and processing time
- Analyze driver and vehicle-level performance

The focus was on clear and business-oriented calculations.

---

## Dashboards & Visuals
The solution includes multiple dashboards designed for different stakeholders:

### Overview Dashboard
- KPI Cards for overall performance
- Trend analysis for orders and delivery metrics

### Hubs Dashboard
- Orders vs hub capacity comparison
- Hub performance ranking
- Hub processing time analysis

### Drivers Dashboard
- Experience vs rating analysis
- Drivers with most delays
- Individual driver performance summary

### Vehicles Dashboard
- Active vs inactive vehicle status
- Orders by vehicle model and type
- Vehicle age vs breakdown analysis

Visuals used include KPI cards, bar charts, line charts, scatter plots, donut charts, and matrix visuals for clarity and ease of interpretation.

---

## Business Insights
- Overloaded hubs contribute significantly to delivery delays
- A small group of drivers accounts for a large portion of delays
- Older vehicles show higher breakdown frequency
- On-time delivery rate has a strong impact on customer satisfaction

---

## Business Value
This dashboard helps:
- Management monitor overall logistics performance
- Operations teams identify bottlenecks and inefficiencies
- HR teams evaluate driver performance and training needs
- Fleet teams plan vehicle maintenance and replacement

Overall, it improves **on-time delivery, operational efficiency, and customer satisfaction**.

---

## Tools Used
- Power BI
- Power Query
- DAX

---

## Author
**Data Analytics & Power BI Project**

This project demonstrates practical experience in data cleaning, modeling, KPI creation, and business-focused dashboard design.

