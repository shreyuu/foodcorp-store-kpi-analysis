# FoodCorp Store KPI Analysis

A data analytics project focused on evaluating FoodCorp store performance using customer-focused KPIs, SQL-based data processing, Databricks notebooks, and Tableau visualisations.

The project compares four FoodCorp retail stores across the UK and recommends the best location for additional marketing investment based on acquisition, retention, revenue, and customer growth metrics.

## Project Overview

FoodCorp operates four stores across London, Birmingham, and Nottingham. The aim of this project is to identify which store has the strongest long-term marketing growth potential.

Instead of relying only on store size or traffic, this analysis uses customer behaviour and performance KPIs to evaluate each store more effectively.

The final recommendation is that **London – Leadenhall Street** is the strongest candidate for additional marketing investment because it shows high customer loyalty, strong revenue per customer, and sustained customer growth.

## Business Objective

The main business question is:

> Which FoodCorp store should receive additional marketing investment to maximise long-term return?

To answer this, the project evaluates customer behaviour across stores using four monthly KPIs.

## KPIs Used

| KPI                       | Description                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Customer Acquisition Rate | Measures the percentage of new customers acquired each month by store.                                              |
| Repeat Purchase Rate      | Measures customer loyalty by calculating the percentage of customers who made more than one transaction in a month. |
| Revenue per Customer      | Measures the average revenue generated per unique customer each month.                                              |
| Customer Growth Rate      | Measures month-on-month growth in the customer base for each store.                                                 |

## Key Findings

- **London – Leadenhall Street** showed the strongest overall performance.
- It achieved an exceptional repeat purchase rate of around **90.18%**, showing very strong customer loyalty.
- It generated stable and high revenue per customer compared with other stores.
- Birmingham – Frederick Street showed strong acquisition peaks but weak retention, meaning many new customers did not return.
- Nottingham – Victoria Street performed moderately well but did not outperform Leadenhall Street.
- London – Lowndes Square showed weaker retention despite being in the same city as Leadenhall Street.

## Final Recommendation

The recommended store for additional marketing investment is:

### London – Leadenhall Street

This store is the best option because it combines:

- Strong customer retention
- High repeat purchase behaviour
- High revenue per customer
- Positive customer growth momentum
- Better expected return on marketing investment

Marketing campaigns in this store are more likely to convert new customers into repeat, high-value customers.

## Project Structure

```text
.
├── Comparitive_Analysis.pdf
├── Databricks_KPI_Notebook.html
├── datas74.db
├── FoodCorp_A1_Poster.pptx
├── FoodCorp_Customer_KPIs.twbx
├── KPI_Definitions.pdf
├── LICENSE
├── load_data.py
├── main.ipynb
├── README.md
├── Report.pdf
└── Untitled Notebook 2025-12-24 14_50_02.html
```

## Files Description

| File                           | Description                                                    |
| ------------------------------ | -------------------------------------------------------------- |
| `Report.pdf`                   | Individual report explaining the analysis and recommendation.  |
| `Comparitive_Analysis.pdf`     | Group comparative analysis report.                             |
| `FoodCorp_Customer_KPIs.twbx`  | Tableau workbook containing KPI dashboards and visualisations. |
| `Databricks_KPI_Notebook.html` | Exported Databricks notebook used for KPI development.         |
| `KPI_Definitions.pdf`          | Document defining KPI formulas and SQL implementation steps.   |
| `FoodCorp_A1_Poster.pptx`      | Group poster presentation summarising insights.                |
| `LICENSE`                      | Repository license file.                                       |

## Methodology

The project follows these main steps:

1. Load FoodCorp transaction data into a database.
2. Use SQL queries to create KPI views.
3. Calculate monthly store-level customer KPIs.
4. Visualise KPI trends using Tableau.
5. Compare stores based on customer acquisition, repeat purchases, revenue per customer, and growth.
6. Recommend the best store for marketing investment.

## KPI Implementation

The KPIs were implemented using SQL views. For example, the repeat purchase rate was calculated as:

```text
Customers with more than 1 transaction in the month
--------------------------------------------------- × 100
Total customers in the month
```

The KPI definition document also includes SQL logic for customer acquisition rate, repeat purchase rate, customer growth rate, and revenue per customer.

## Tools and Technologies

- Python
- SQL
- SQLite
- Databricks
- Tableau
- Jupyter Notebook
- Pandas
- Data visualisation
- KPI analysis

## Visualisation

The project includes Tableau dashboards and visualisations showing:

- Customer acquisition trends
- Repeat purchase rates
- Revenue per customer
- Customer growth rate
- Store-level KPI comparison

The group poster also summarises the main insights, including total revenue of **£1,291,690.23** and the finding that London – Leadenhall Street had the strongest growth and retention.

## Conclusion

This project shows how customer-focused KPIs can provide better marketing investment guidance than simple store size or traffic measures.

The analysis concludes that **London – Leadenhall Street** should receive additional marketing investment because it has the strongest combination of loyalty, revenue, and sustainable growth potential.

## Author

**Shreyash Meshram**  
MSc Business Analytics  
University of Nottingham

## Module

**BUSI4369 – Data at Scale: Management, Processing, Visualization**  
Nottingham University Business School
