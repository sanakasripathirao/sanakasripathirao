# Sanaka Sripathi Rao

Third-year B.Tech Data Science & AI student in Chennai. I build analyses that end in a
decision, not a notebook that ends in a chart.

**Currently:** data analytics intern at ElevanceSkills (project-based program).
**Looking for:** a paid Data Analyst / Data Science internship — remote, or Chennai /
Bengaluru on-site.

**[Portfolio →](https://sanakasripathirao.github.io)** · everything on one page, with the numbers.

---

### What I've built

**[Customer Churn Prediction](https://github.com/sanakasripathirao/telco-churn-prediction)** · `Python` `scikit-learn`
Churn classifier on 7,043 customers — **0.839 ROC-AUC on held-out data**, catching 243 of
372 churners at 60% precision. Preprocessing stayed inside a pipeline and the threshold was
tuned on training folds only, so no test data leaked. The finding that matters: **contract
type is a 15x churn lever** (42.6% month-to-month vs 2.8% two-year), which turns a model
into a retention decision worth ~$205K over blanket discounting.

**[Olist E-Commerce: Delivery Performance](https://github.com/sanakasripathirao/olist-ecommerce-sql)** · `SQL` `SQLite` `Python`
**99,441 orders across 8 relational tables**, joined with CTEs and window functions rather
than exported to Pandas. Late delivery drops the average review from **4.30 to 2.57 stars**,
with 53.9% of late orders scoring 1–2 stars against 9.2% on time — on an 8.1% late rate
against an estimate padded by 11 days. Includes the confounded result I caught and re-tested
(z = −2.59, p = 0.0096).

**[Data Job Market: What Postings Ask For](https://github.com/sanakasripathirao/data-job-market)** · `Python` `REST API` `regex`
**650 live data-role postings** pulled from a job API and scored against a 47-tool
dictionary. The title predicts the stack: analyst postings name **SQL (36%), Excel (29%) and
Power BI (26%)**, while engineer postings name **Python (70%) and AWS (47%)**. The pull
script re-runs the whole analysis in about a minute.

---

### Tools

`Python` `SQL (MySQL, SQLite)` `Pandas` `NumPy` `scikit-learn` `Power BI` `Excel`
`Matplotlib` `Git` `Jupyter`

### Elsewhere

[LinkedIn](https://linkedin.com/in/sanakasripathirao) · sanakasai007@gmail.com · +91 70136 30109
