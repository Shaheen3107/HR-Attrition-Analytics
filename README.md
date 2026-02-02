# 🔥 **HR ATTRITION ANALYTICS PROJECT** (Pandas & Matplotlib)

---

## 📌 **PROJECT OVERVIEW**

This project demonstrates **end-to-end HR analytics** using **Python, Pandas, and Matplotlib**. It covers **core HR metrics**, **attrition analysis**, and an **advanced rule-based risk scoring approach** to identify employees likely to leave.

This project is designed to be **resume-ready, GitHub-ready, and interview-ready**.

---

## 🎯 **BUSINESS OBJECTIVES**

* Analyze **salary distribution** across the organization
* Generate **department-wise salary statistics**
* Identify **top earners per department**
* Detect **duplicate employee records**
* Analyze **employee attrition patterns**
* Identify **high-risk employees** using rule-based logic
* Visualize insights for **HR decision-making**

---

## 🗂️ **PROJECT STRUCTURE**

```
HR-Attrition-Analytics/
│
├── data/
│   └── HR_attrition_analytics.csv
│
├── notebooks/
│   └── HR_Attrition_Analytics.ipynb
│
├── outputs/
│   └── charts/
│       ├── Salary_distribution.png
│       ├── Attrition_count.png
│       ├── Attrition_by_department.png
│       ├── Salary_vs_Attrition.png
│       └── Risk_Score_Distribution.png
├── requirements.txt
│
└── README.md
```

---

## 📁 **DATASET DESCRIPTION (`HR_attrition_analytics.csv`)**

| Column           | Description              |
| ---------------- | ------------------------ |
| emp_id           | Employee ID              |
| age              | Employee age             |
| department       | Department name          |
| salary           | Annual salary            |
| years_at_company | Experience in years      |
| job_satisfaction | Satisfaction level (1–5) |
| attrition        | Yes / No                 |

⚠️ *This is a sample dataset created purely for analytical and learning purposes.*

---

## 🔹 **PHASE 1: BASIC HR ANALYTICS**

* Salary distribution analysis
* Department-wise salary statistics
* Highest paid employee per department
* Duplicate employee detection

### 🛠️ Pandas Skills Used

* `groupby`, `agg`
* `idxmax`
* `duplicated`

---

## 🔹 **PHASE 2: ATTRITION ANALYSIS**

* Overall attrition rate
* Department-wise attrition comparison
* Salary vs attrition analysis
* Experience vs attrition analysis

### 🛠️ Pandas Skills Used

* `value_counts(normalize=True)`
* `crosstab`
* Conditional filtering

---

## 🔹 **PHASE 3: ATTRITION RISK SCORING (ADVANCED – OPTIONAL)**

A **rule-based attrition risk score** is created using:

* Salary below company median
* Tenure ≤ 2 years
* Job satisfaction ≤ 2

Each condition contributes **1 risk point**, resulting in a score from **0 to 3**.

📌 *This phase demonstrates advanced analytical thinking (not machine learning).*

---

## 📊 **DATA VISUALIZATIONS (MATPLOTLIB)**

* Salary distribution histogram
* Attrition count bar chart
* Attrition by department
* Salary vs attrition boxplot
* Attrition risk score distribution

These visualizations help HR teams **quickly identify trends and risks**.

---

## 🧠 **KEY INSIGHTS**

* IT department shows relatively **higher attrition**
* Employees with **lower salaries** tend to leave more
* Employees with **≤ 2 years tenure** show higher attrition risk
* Risk scoring helps HR focus on **high-risk employees only**

---

## 🛠️ **TOOLS & TECHNOLOGIES**

* Python
* Pandas
* Matplotlib
* Jupyter Notebook

---

## ▶️ **HOW TO RUN THE PROJECT**

```bash
pip install -r requirements.txt

---


