# 🔄 CSV → SQL → Power BI Workflow

This project follows an end-to-end data analytics process where raw data from CSV files is first loaded into a SQL database, transformed using SQL queries, and then connected to Power BI for visualization.

## 🗂️ Step 1: Load CSV File into SQL
- Imported raw transaction data from CSV files into a SQL database
- Created tables with appropriate data types
- Ensured data consistency and integrity during the load process

### 🔹 Example Process
- Create table in SQL
- Use CSV import tools (BULK INSERT / Import Wizard)
- Validate row counts and column formats

## 🧹 Step 2: Data Cleaning & Transformation (SQL)
- Removed duplicates and handled missing values
- Converted date fields and derived time-based columns (Quarter, Month)
- Aggregated transaction data for analysis
- Prepared analytics-ready datasets using SQL queries

### 🔹 SQL Techniques Used
- SELECT, WHERE, GROUP BY, CASE
- Aggregations (SUM, COUNT)
- Date functions
- Joins (if multiple tables)

## 🔗 Step 3: Connect SQL to Power BI
- Connected Power BI directly to the SQL database
- Imported SQL views / queries into Power BI
- Set correct data types and relationships
- Enabled refresh for updated data

## 📐 Step 4: Data Modeling & Measures (Power BI)
- Created calculated measures using DAX
- Built KPIs
    - 💰 Total Revenue
    - 💳 Interest Earned
    - 🔢 Total Transaction Count
- Designed a clean star-like data model

## 📊 Step 5: Dashboard Creation (Power BI)
- Built interactive dashboards with:
- KPI cards
- Bar, column, and line charts
- Slicers for Quarter, Gender, Card Category, Usage Type
- Focused on clear layout and business storytelling

## 🛠 Tools & Technologies
- 📁 CSV Files (Raw Data Source)
- 🗄️ SQL Database
- 📊 Power BI
- 🔄 Power Query
- 📈 DAX

## 🎯 Project Objective
To demonstrate a real-world data analytics pipeline from raw CSV data to SQL database and Power BI dashboards, enabling accurate insights and data-driven decisions.
