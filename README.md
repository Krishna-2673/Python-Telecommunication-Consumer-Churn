# 📱 Telecommunication Customer Churn — Exploratory Data Analysis (EDA)

An exploratory data analysis project using **Python**, **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn** to inspect, clean, and visualize customer churn patterns on the **Telco Customer Churn** dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`).

---

## 📋 Project Overview

Understanding why customers leave (churn) is critical for subscription and telecommunications businesses to improve retention and lifetime value. This notebook walks through initial data exploration, data type and value cleaning, statistical summaries, and visual breakdowns of customer churn across key attributes.

### Dataset Highlights
* **Records & Features:** `7,043` customer records across `21` columns (`147,903` total data cells)
* **Missing & Duplicate Rows:** `0` explicit `NaN`/`null` entries and `0` duplicate rows detected during initial checks
* **Numeric & Categorical Mix:** Includes `tenure` (`0`–`72` months, mean `~32.37`), `MonthlyCharges` (`$18.25`–`$118.75`, mean `~$64.76`), `TotalCharges`, `SeniorCitizen`, contract/service flags, payment/billing info, and target variable `Churn`

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
| :--- | :--- |
| **Language** | Python (`%matplotlib inline` Jupyter Notebook) |
| **Data Manipulation** | `pandas`, `numpy` |
| **Data Visualization** | `matplotlib`, `seaborn` |

---

## 🔍 Analysis Workflow

### 1. Data Ingestion & Initial Inspection
* Loaded `WA_Fn-UseC_-Telco-Customer-Churn.csv` into a Pandas DataFrame (`df`).
* Previewed records with `.head()`, `.tail()`, and `.sample(5)`.
* Inspected dataset dimensions (`.shape`, `.size`, `.columns`), data types (`.dtypes`, `.info()`), summary statistics (`.describe()`), and Pearson & Spearman correlations on numeric features.

### 2. Data Cleaning & Transformation
* **`TotalCharges` Type Conversion:** Identified blank string entries (`' '`) causing `TotalCharges` to be stored as an `object` dtype; replaced `' '` with `'0'` and cast values to `float` (`0.0` to `8684.8`).
* **`SeniorCitizen` Formatting:** Mapped binary indicators (`0` / `1`) to categorical labels (`'No'` / `'Yes'`) and normalized to lowercase `'no'` / `'yes'`.

### 3. Exploratory Data Visualization
* **Overall Churn Distribution:** Count plot (`sns.countplot` with `bar_label`) and pie chart (`plt.pie` with percentage labels) showing the volume and share of churned vs. retained customers.
* **Demographic & Segment Breakdowns:** Grouped count plots comparing `Churn` across `gender` (`Male`: `3,555`, `Female`: `3,488`) and `SeniorCitizen` status.

---
