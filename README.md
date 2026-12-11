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

**[InternShield: Live Internship Discovery & Scam Screening](https://github.com/sanakasripathirao/internshield)** · `Python` `FastAPI` `scikit-learn`
A live platform that pulls **current internships from Greenhouse and Ashby**, scores every
description with a scam detector trained on **17,880 real postings**, and quotes the exact
phrase behind each warning. **0.990 ROC-AUC / 0.931 PR-AUC** on 3,576 held-out ads, with the
threshold chosen on validation only. Listings that disappear from a full board are marked
removed; nothing is seeded or faked.

---

### Tools

`Python` `SQL (MySQL, SQLite)` `Pandas` `NumPy` `scikit-learn` `Power BI` `Excel`
`Matplotlib` `Git` `Jupyter`

### Elsewhere

[LinkedIn](https://linkedin.com/in/sanakasripathirao) · sanakasai007@gmail.com · +91 70136 30109
