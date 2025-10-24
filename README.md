# SQL Data Analysis and Visualization

This repository is a curated collection of advanced **SQL learning modules and projects** focused on analytical querying, statistical computation, and visualization workflows.  
It combines structured coursework, hands-on labs, and real-world projects for mastering SQL-based data analysis.

**Author:** Hanna Mersha  
**Category:** Data Analytics & Visualization  
**Technologies:** MySQL, PostgreSQL, Power BI, Tableau, Python (optional integration)

---

## 📁 Repository Structure
```
SQL-Data-Analysis-and-Visualization/
│
├── Advanced SQL for Data Science/           # Complex joins, window functions, and CTEs
├── Advanced SQL for Data Scientists/        # Query optimization, indexing, and performance tuning
├── Database Clinics - MySQL/                # MySQL deep dives, schema design, normalization
├── Project - Analyze International Development Data/  # Real-world capstone analysis
├── SQL for Data Analysis/                   # Aggregations, filtering, grouping, and joins
├── SQL for Exploratory Data Analysis/       # Statistical summaries and hypothesis exploration
├── SQL for Statistics Essential/            # Statistical metrics using SQL
└── .gitignore                               # Excluded files configuration
```

---

## 🎯 Learning Objectives
- Master **intermediate-to-advanced SQL** for analytics and business intelligence  
- Apply SQL to **real-world datasets** (development indicators, economic data, etc.)  
- Perform **statistical and exploratory data analysis** within SQL  
- Integrate SQL queries with **data visualization tools** like Power BI and Tableau  
- Build **reusable analytical scripts** and database procedures for large datasets  

---

## 🧱 Key Concepts Covered
| Module | Core Focus |
|--------|-------------|
| **SQL for Data Analysis** | Aggregations, CASE statements, data grouping |
| **Exploratory Data Analysis** | Correlation, distribution, trend analysis |
| **Advanced SQL for Data Science** | Window functions, CTEs, subqueries |
| **Database Clinics - MySQL** | Schema normalization, joins, constraints |
| **Statistics Essential** | Mean, variance, covariance, correlation in SQL |
| **Project** | Real-world international development dataset analysis |

---

## 🗃 Example Analytical Query

### Calculate Average GDP Growth by Region
```sql
SELECT 
    region,
    ROUND(AVG(gdp_growth), 2) AS avg_growth
FROM development_data
WHERE year BETWEEN 2010 AND 2020
GROUP BY region
ORDER BY avg_growth DESC;
```

### Identify Top 5 Countries by Life Expectancy
```sql
SELECT 
    country,
    MAX(life_expectancy) AS highest_life_expectancy
FROM health_indicators
GROUP BY country
ORDER BY highest_life_expectancy DESC
LIMIT 5;
```

---

## 📊 Visualization Integration
- Export SQL outputs as `.csv` or connect BI tools directly to database views  
- Create dashboards in **Power BI** or **Tableau** showing:
  - GDP vs Life Expectancy
  - Income Classification by Region
  - Correlation Heatmaps using SQL-generated aggregates  

---

## ⚙️ Setup Instructions
1. Install **MySQL** or **PostgreSQL**  
2. Import datasets used in each folder  
3. Execute queries or `.sql` scripts via:
   ```bash
   mysql -u root -p < script_name.sql
   ```
4. Optionally, use **Jupyter Notebook / Python SQLAlchemy** to integrate queries with pandas or matplotlib.

---

## 🧠 Skills Developed
- Data Wrangling and Cleaning in SQL  
- Exploratory Data Analysis (EDA)  
- Descriptive Statistics  
- Advanced SQL Query Optimization  
- Data Visualization Integration  
- Business Reporting & KPI Development  

---

## 📜 License
MIT License © 2025 Hanna Mersha  
This project is open for educational and research use with attribution.

---

## 🙌 Acknowledgements
Inspired by real-world data science practices and analytics coursework integrating SQL (at Atrons.ai), data visualization, and applied statistics.
