# SaaS Product Analysis — Olist E-Commerce Platform

## Overview

For this project, I put myself in the role of a product analyst at a SaaS 
company that had just shipped a new feature. My task was to measure how that 
feature impacted the business and its users across five key areas: revenue, 
user behaviour, statistical significance, retention, and churn.

I used the Olist Brazilian E-Commerce dataset because it is real world data 
from a real company, which means the story I tell with it is grounded in 
something that actually happened rather than simulated numbers. The feature 
release in this analysis is modelled as Olist's new seller onboarding process, 
which we set at July 2017 based on observable changes in the data.

---

## The Five Analyses

**1. MRR (Monthly Recurring Revenue)**
Measured whether the business was growing and whether revenue changed after 
the product launch. Revenue grew from roughly R$127K in January 2017 to over 
R$1.1M by November 2017, nearly a 6x increase in under a year.

**2. Product Release Impact**
Looked at delivery times, review scores and average order values before and 
after the launch. The most surprising finding here was that review scores 
actually dropped after the launch, from 4.20 to 4.15, even as order volumes 
exploded. More sellers came on board but not all of them maintained the same 
quality of service.

**3. A/B Testing**
Used a two-sample t-test to determine whether the differences between pre and 
post launch were statistically significant. The order value difference was not 
significant (p = 0.87). The review score difference was highly significant 
(p = 0.000001), confirming the drop was real and not random noise.

**4. Cohort Analysis**
Grouped customers by their first purchase month and tracked repeat purchase 
rates. Pre-launch cohorts showed repeat rates between 4% and 7%. Post-launch 
cohorts appeared to decline but this is largely explained by time bias: 
customers who joined in late 2018 simply had less time to return before the 
dataset ends. The low overall repeat rate also suggests Olist functions more 
like a one-time marketplace than a regular shopping destination.

**5. Churn Analysis**
Defined churned customers as those who had not ordered in the last 6 months 
of the dataset. Overall churn was 65.9%. Post-launch customers showed a 60.3% 
churn rate. Active customers spent slightly more on average (R$161.73) 
compared to churned customers (R$155.12).

---

## Key Data Quality Finding

During cohort analysis, all cohorts showed zero repeat customers which seemed 
wrong. After investigation, I found that Olist assigns a unique `customer_id` 
to every individual order rather than to every person. The `customer_unique_id` 
field tracks the actual person across multiple orders. Switching to the correct 
field revealed that 3,345 customers had placed more than one order. This is 
the kind of issue that proper sanity checks at the start of any analysis would 
catch early.

---

## Tools and Skills Demonstrated

- **Python:** Pandas, Matplotlib, Seaborn, SciPy (statistical testing)
- **SQL:** PostgreSQL with complex CTEs, window functions, joins, and aggregations
- **Database:** PostgreSQL setup and administration, SQLAlchemy for Python connection
- **Statistics:** Two-sample t-test, p-value interpretation, time bias in cohort analysis
- **Environment:** GitHub Codespaces, Jupyter Notebooks
- **Data Source:** Olist Brazilian E-Commerce Dataset (Kaggle)

---

## How to Reproduce

1. Clone this repository
2. Download the Olist dataset from Kaggle:
   https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
3. Place the CSV files in a `data/` folder in the project root
4. Install PostgreSQL and create a database called `olist`
5. Create a user called `analyst` with password `olist123` and grant privileges
6. Install Python dependencies
7. Open `notebooks/olist_analysis.ipynb` and run all cells

---

## Author

**Rachel Okoduwa**

