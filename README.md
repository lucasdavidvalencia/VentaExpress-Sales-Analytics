# VentaExpress Sales Analytics | Data Cleaning & Exploratory Analysis

## 📊 Project Overview

Comprehensive data cleaning and sales analysis project for VentaExpress, an e-commerce platform. Analyzed Q4 2024 sales data (750+ transactions) across Mexico and Colombia to identify key business insights and recommend inventory optimization strategies.

**Key Achievement:** Identified Tablets as top-performing product category (28% of sales volume) and Monterrey as highest-revenue city ($2.9M total sales).

---

## 🎯 Business Questions Answered

- **What was the total revenue for Q4 2024?** → $2.9M
- **Which product category drove the most sales?** → Tablets (28% volume)
- **Which city generated the highest revenue?** → Monterrey
- **What was the average transaction value?** → $3,910
- **What are seasonal trends in sales?** → Identified peak months

---

## 🛠️ Tools & Technologies

- **Data Cleaning:** Python (Pandas, NumPy)
- **Analysis:** Exploratory Data Analysis (EDA)
- **Visualization:** Google Sheets charts, conditional formatting
- **Documentation:** Executive summary with C-F-I methodology

---

## 📂 Project Structure

VentaExpress-Sales-Analytics/
├── README.md (this file)
├── data/
│   └── VentaExpress_Data_Analysis.xlsx
│       ├── Datos_Originales (raw data - 750+ transactions)
│       ├── Datos_Limpios (cleaned data with standardized formats)
│       ├── Análisis (KPI calculations)
│       ├── Visualizaciones (charts and graphs)
│       └── Informe_Ejecutivo (executive summary)
└── images/ (screenshots of analysis)

---

## 📊 Key Metrics & Findings

| Metric | Value |
|--------|-------|
| Total Transactions | 750+ |
| Total Revenue | $2,900,000 |
| Average Transaction | $3,910 |
| Top Product | Tablets (28%) |
| Top City | Monterrey |
| Data Quality Issues Found | Duplicates, missing values, format inconsistencies |
| Data Quality Issues Resolved | 100% |

---

## 🔍 Data Cleaning Process

**Problems Identified & Resolved:**
- ✅ Removed duplicate records (0 duplicates found)
- ✅ Standardized city names (applied PROPER function)
- ✅ Fixed inconsistent date formats (dd/mm/yyyy)
- ✅ Handled missing values in price and quantity fields
- ✅ Split product information into Category, Type, and Specifications
- ✅ Applied currency formatting to all monetary fields

---

## 📈 Analysis & Insights

### Sales by City
- **Top 3 Cities:** Monterrey, Bogotá, Ciudad de México
- **Lowest Performer:** Tulum (0.3% of sales)
- **Recommendation:** Focus promotional campaigns in top 3 cities

### Product Performance
- **Tablets:** 28% of sales (highest volume)
- **Auriculares:** Secondary performer
- **Laptops:** High value, lower volume
- **Recommendation:** Maintain Tablet inventory levels; consider bundle deals

### Seasonal Trends
- Sales peaked in specific months
- Identified week-to-week variations
- **Recommendation:** Plan inventory based on seasonal patterns

---

## 💡 Key Recommendations

1. **Inventory Optimization:** Prioritize Tablet stock given 28% sales volume
2. **Geographic Focus:** Increase marketing efforts in Monterrey (top revenue city)
3. **Pricing Strategy:** Analyze price sensitivity by product category
4. **Customer Segmentation:** Develop targeted campaigns for high-value customers

---

## 📚 Skills Demonstrated

- Data Profiling & Quality Assessment
- Data Cleaning & Standardization
- Exploratory Data Analysis (EDA)
- KPI Calculation & Interpretation
- Data Visualization & Storytelling
- Executive Communication (C-F-I Framework)
- Attention to Detail & Precision

---

## 📖 How to Use This Project

1. **Download the Excel file** from the `data/` folder
2. **Review each sheet** in order: Datos_Originales → Datos_Limpios → Análisis → Visualizaciones → Informe_Ejecutivo
3. **Check the Informe_Ejecutivo sheet** for the executive summary
4. **View charts** in the Visualizaciones sheet to understand trends

---

## 🎓 Course Context

**TripleTen Bootcamp - Data Analysis**
- **Sprint:** 1 - Data Quality & Data Generation
- **Focus:** Data cleaning, quality assurance, exploratory analysis
- **Completion Date:** Q1 2025

---
