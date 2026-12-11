# 📦 Inventory Management & Supply Chain Analysis
### SQL Server | Power BI | DAX | Data Analytics

## 📌 Project Overview

This project focuses on analyzing inventory performance across multiple factories using SQL Server and Power BI.

The objective is to transform raw inventory data into meaningful business insights by monitoring stock availability, reserved inventory, in-transit quantities, product performance, and inventory value.

An interactive Power BI dashboard was developed to help identify inventory risks, monitor stock health, and support data-driven inventory management decisions.

## 🎯 Business Objectives

- Monitor inventory levels across multiple factories.
- Analyze available, reserved, and in-transit stock.
- Identify products with potential inventory shortages.
- Evaluate inventory value and stock distribution.
- Monitor inventory health and operational performance.
- Support better inventory planning and decision-making.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server | Database creation, querying, and data preparation |
| Power BI | Interactive dashboard development |
| DAX | Calculated measures and KPI development |
| Power Query | Data transformation and cleaning |
| Excel / CSV | Supporting data preparation |

## 🗄️ Database Structure

The project uses a dimensional data model consisting of the following tables:

| Table | Description |
|---|---|
| FactInventory | Inventory transaction and stock information |
| DimFactory | Factory-related information |
| DimProduct | Product attributes and classifications |
| DimDate | Date dimension for time-based analysis |

A SQL view, `vw_PowerBI_FactInventorySummary`, was created to prepare inventory information for Power BI reporting.

## 📊 Dashboard Overview

The Power BI dashboard provides an overview of inventory performance through key performance indicators and interactive visualizations.

### Key Performance Indicators (KPIs)

- Total On-Hand Inventory
- Available Inventory
- Reserved Inventory
- In-Transit Inventory
- Available Inventory %
- Reserved Inventory %
- Total Inventory Value
- Stock Health

### Key Analysis Areas

**1. Factory Performance**
- Compare inventory levels across factories.
- Monitor stock availability and reservation levels.

**2. Product Analysis**
- Analyze inventory by product, category, and segment.
- Identify products requiring inventory attention.

**3. Stock Health Monitoring**
- Classify inventory into Healthy, Monitor, and Critical categories.
- Highlight potential inventory risks.

**4. Inventory Value Analysis**
- Monitor inventory value.
- Understand the distribution of inventory value across products and factories.

## 📈 Inventory Health Classification

A DAX-based classification was developed to monitor inventory health.

| Classification | Business Rule |
|---|---|
| Healthy | Available % ≥ 80% and Reserved % ≤ 20% |
| Monitor | Available % ≥ 75%, but does not meet Healthy criteria |
| Critical | Available % < 75% |

These thresholds are used as analytical indicators for this project.

## 📷 Dashboard Preview

## 📸 Dashboard Preview

### 1. Inventory Management Dashboard
![Inventory Management Dashboard](Screenshots/Screenshot%20Inventory%20Management.png)

### 2. Stock Analysis
![Stock Analysis](Screenshots/Screenshot%20-%20Stock%20Analysis.png)

### 3. Inventory Value Analysis
![Inventory Value Analysis](Screenshots/Screenshot%20-%20Inventory%20Value.png)

### 4. Factory View
![Factory View](Screenshots/Screenshot_Factory%20View.png)

## 💡 Key Learning Outcomes

- Designing and working with relational databases.
- Writing SQL queries and creating reporting views.
- Connecting SQL Server with Power BI.
- Developing DAX measures and calculated KPIs.
- Transforming and preparing data using Power Query.
- Building interactive dashboards for business analysis.
- Translating inventory data into actionable business insights.

## 📁 Project Structure

```text
Inventory-Management-Analysis/
│
├── SQL/
│   ├── Create_Tables.sql
│   ├── Insert_Data.sql
│   └── Create_Views.sql
│
├── PowerBI/
│   └── Inventory_Management_Dashboard.pbix
│
├── Screenshots/
│   ├── Dashboard_Overview.png
│   └── Product_Analysis.png
│
└── README.md
```

## 👩‍💻 Author

**Rupakshi Mathur**

Data Analytics | Business Intelligence | Market Research

Tools: SQL Server | Power BI | DAX | Excel

---

*This is a portfolio project developed for learning and demonstrating practical data analytics and business intelligence skills.*
