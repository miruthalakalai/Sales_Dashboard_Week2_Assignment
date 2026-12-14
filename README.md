# Power BI Week 2 – Data Modeling & Sales Visualization

## 📌 Project Overview
This project focuses on data modeling, table relationships, calendar table creation, and interactive sales visualization using Microsoft Power BI.

The project uses the Sample Superstore dataset to analyze regional sales performance and monthly revenue trends.

## 🎯 Objectives
- Understand data modeling in Power BI.
- Create relationships between multiple tables.
- Build dimension tables.
- Create a Calendar table using DAX.
- Develop interactive sales visualizations.
- Analyze regional and monthly sales performance.

## 📂 Dataset
**Dataset:** Sample Superstore Dataset (Kaggle)

The dataset contains sales, customer, product, order date, region, quantity, and profit information.

## 🛠️ Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization

## 🔗 Data Modeling

Created the following tables:

1. **Sample - Superstore** – Main sales table.
2. **Regions** – Region and Region ID.
3. **Customers** – Customer ID and Customer Name.
4. **Products** – Product ID, Product Name, and Category.
5. **Calendar** – Date, Year, Month, and Day.

### Relationships
- Sample - Superstore → Regions (Region ID)
- Sample - Superstore → Customers (Customer ID)
- Sample - Superstore → Products (Product ID)
- Calendar → Sample - Superstore (Date and Order Date)

### DAX Implementation

**Region ID**
```DAX
Region ID =
SWITCH(
    [Region],
    "Central", 1,
    "East", 2,
    "South", 3,
    "West", 4
)
```

**Calendar Table**
```DAX
Calendar =
CALENDAR(
    MIN('Sample - Superstore'[Order Date]),
    MAX('Sample - Superstore'[Order Date])
)
```

**Year**
```DAX
Year = YEAR(Calendar[Date])
```

**Month**
```DAX
Month = FORMAT(Calendar[Date], "MMMM")
```

**Day**
```DAX
Day = DAY(Calendar[Date])
```

## 📊 Visualizations Developed

### 1. Region-wise Sales Analysis
- Clustered Bar Chart
- Displays sales performance across Central, East, South, and West regions.

### 2. Monthly Sales Analysis
- Interactive Month Slicer
- Allows users to filter sales data by month.

### 3. Revenue Trends Analysis
- Line Chart
- Displays monthly sales trends across different regions.
- Uses Region as the legend for comparison.

### 4. Dashboard Formatting
- Customized chart titles.
- Formatted legends and data labels.
- Designed an interactive dashboard layout.

## 📈 Key Outcome
Developed an interactive Power BI Sales Dashboard with multiple related tables, date-based analysis, and regional sales comparisons.

## 🎓 Skills Gained
- Data Modeling
- One-to-Many Relationships
- Star Schema Fundamentals
- DAX Calculations
- Calendar Table Creation
- Date Hierarchies
- Interactive Visualizations
- Sales Trend Analysis

---

**Project:** Power BI Developer Internship – Week 2  
**Focus:** Data Modeling & Visualization  
**Dataset:** Sample Superstore – Kaggle
