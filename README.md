# Analytical CRM for a Bank: Customer Churn Analysis

**Why do customers leave a bank, and what will make them stay?**

An end-to-end analytics capstone built with **MySQL, Power BI and an interactive web portfolio**. It turns 10,000 customer records (2016–2019, France, Spain and Germany) into a clear picture of who churns, where, and what to do about it.

[![Live Demo](https://img.shields.io/badge/Live_Demo-adithyabankcrm.netlify.app-FF4D6D?style=for-the-badge)](https://adithyabankcrm.netlify.app/)

**Author:** Adithya Patel · [Portfolio](https://adithyapatel.netlify.app) · [LinkedIn](https://linkedin.com/in/adithyapatel-analyst/) · [GitHub](https://github.com/adithyapatel792)

---

## Live demo

**[adithyabankcrm.netlify.app](https://adithyabankcrm.netlify.app/)**

You can also open `index.html` in any browser. No install or build step is needed.

The site lets you explore the data yourself:

- **Customer dot map:** all 10,000 customers as dots. Filter by region, age, products and engagement, and the churn rate updates live.
- **Churn explorer:** compare churn across eight lenses, from geography to credit score and tenure.
- **Risk scorer:** describe a customer and see how many similar customers left.
- **SQL viewer:** selected queries with their results.
- **Dashboard gallery:** the three Power BI dashboards.

## Key findings

| Finding | Result |
|---|---|
| Overall churn rate | **20.37%** (2,037 of 10,000 customers) |
| Highest-risk age group | **50+ years: 44.65%**, versus 7.52% for ages 18–30 |
| Highest-risk region | **Germany: 32.44%**, double France at 16.15% |
| Product depth | 1 product: 27.71% churn. 2 products: 7.58% |
| Credit health | Poor scores (300–579) churn at 22.02%, the highest segment |
| Credit card ownership | 20.18% vs 20.81%, almost no difference |
| Churn trend | Steady near 20% every year, peaking at 22.35% in 2017 |

**Data quality fix:** 735 customers marked as exited were still flagged as active members. I corrected this in SQL before analysis so engagement findings are not biased.

## Recommendations

1. Target the 50+ segment with dedicated relationship managers and simpler product terms.
2. Cross-sell single-product customers into a second product.
3. Add a retention touchpoint around the five-year tenure mark, where attrition spikes.
4. Investigate service quality and competition in Germany.
5. Add a real-time CRM "churn risk" flag for inactive, single-product customers.
6. Improve support responsiveness, the most controllable churn driver.

## Data model

Seven related tables joined on `CustomerId`:

`Bank_Churn` (fact table) · `CustomerInfo` · `Gender` · `Geography` · `ActiveCustomer` · `CreditCard` · `ExitCustomer`

## Tech stack

- **SQL (MySQL):** schema, data load, cleaning, 21 answered business questions (19 objective, 2 subjective) using joins, window functions, CTE-style subqueries and CASE segmentation
- **Power BI:** three dashboards covering demographics, churn and product engagement
- **HTML, CSS and JavaScript:** the interactive portfolio site, with no frameworks
- **PowerPoint:** the leadership presentation

## Repository structure

```
├── index.html                       # Interactive portfolio site
├── sql/
│   └── Bank_Crm.sql                 # Full database + all answered queries
├── powerbi/
│   └── Bank_CRM_Adi.pbix            # Power BI dashboards
├── presentation/
│   └── Bank_CRM_Adithya_Patel.pptx  # Management presentation
└── README.md
```

## How to run

**SQL:** open `sql/Bank_Crm.sql` in MySQL Workbench and click the lightning bolt. It creates the `bank_crm` database, loads all tables and runs every query.

**Power BI:** open `powerbi/Bank_CRM_Adi.pbix` in Power BI Desktop.

**Website:** open `index.html` in a browser. No install or build step is needed.

## Contact

Open to data analyst opportunities. Reach me through [LinkedIn](https://linkedin.com/in/adithyapatel-analyst/).
