\# Customer Churn Prediction \& Retention Dashboard



\## 📌 Project Overview

This project focuses on predicting telecom customer churn and providing actionable retention strategies. Using a dataset of 7,043 customers, I built a predictive machine learning pipeline and integrated the outputs into a SQL database and an interactive Power BI analytics dashboard to track revenue at risk.



\## 📊 Key Features \& Methodology

\* \*\*Data Pre-processing:\*\* Handled missing values, applied one-hot encoding across 15 categorical features, and resolved multicollinearity ($r=0.9996$) using Pandas.

\* \*\*Machine Learning:\*\* Trained and evaluated Logistic Regression and Random Forest models. The Logistic Regression model achieved \*\*79.8% accuracy\*\*, \*\*63.8% precision\*\*, and \*\*55.1% recall\*\*.

\* \*\*Database Integration:\*\* Exported predictions to MySQL, creating 4 SQL views utilizing window functions (`RANK() OVER PARTITION BY`) to segment high-risk customers for targeted retention outreach.

\* \*\*Power BI Dashboard:\*\* Developed an interactive dashboard featuring KPI cards, risk-tier segmentation tracking $88,331/month in revenue at risk, and a "What-If" parameter simulation.



\## 🚀 Key Business Insights

\* Month-to-month contract customers churn at an alarming rate of \*\*43%\*\*, compared to under \*\*3%\*\* for users on two-year contracts. 

\* Targeting the identified 1,054 high-risk customers with proactive retention campaigns is recommended.



\## 🛠️ Tech Stack

\* \*\*Language:\*\* Python (Pandas, Scikit-learn)

\* \*\*Database:\*\* MySQL

\* \*\*BI Tool:\*\* Power BI
