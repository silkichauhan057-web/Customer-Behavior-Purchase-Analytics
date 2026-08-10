# Customer-Behavior-Purchase-Analytics
# 📊 Customer Behavior & Purchase Analytics

## Overview

This project analyzes customer shopping behavior and purchase patterns using **Python, SQL, and Power BI**. The goal is to clean and explore customer data, identify meaningful business insights, and present the findings through an interactive dashboard and analytical report.

The project follows a complete **data analytics workflow**, from raw dataset loading and data cleaning to SQL analysis, visualization, reporting, and presentation.

---

## 📁 Dataset

The dataset contains customer shopping and purchase-related information, including:

* Customer demographics
* Product categories
* Purchase amounts
* Purchase frequency
* Review ratings
* Discounts and subscriptions
* Payment methods
* Shopping preferences

The dataset was loaded and processed using **Python and Pandas**.

---

## 🛠️ Tools & Technologies

| Tool                                | Purpose                            |
| ----------------------------------- | ---------------------------------- |
| **Python**                          | Data loading, cleaning & analysis  |
| **Pandas**                          | Data manipulation and EDA          |
| **NumPy**                           | Numerical operations               |
| **SQL**                             | Business queries and data analysis |
| **MySQL / PostgreSQL / SQL Server** | Database analysis                  |
| **Power BI**                        | Interactive dashboard              |
| **Gamma**                           | Project presentation (PPT)         |
| **Excel / CSV**                     | Dataset and supporting analysis    |

---

## 🔄 Project Workflow

### 1. Data Loading

* Imported the dataset into Python using Pandas.
* Checked the dataset structure, columns, and data types.
* Examined the number of rows and columns.

### 2. Exploratory Data Analysis (EDA)

Performed EDA to understand customer behavior and identify patterns.

Key activities included:

* Checking data distribution
* Identifying missing values
* Detecting duplicate records
* Analyzing categorical and numerical variables
* Studying purchase behavior
* Examining customer ratings and spending patterns

### 3. Data Cleaning

The dataset was prepared for analysis by:

* Handling missing values
* Removing duplicate records
* Correcting data types
* Standardizing column values
* Creating useful calculated columns
* Preparing clean data for SQL and Power BI

### 4. SQL Analysis

The cleaned dataset was imported into a relational database and analyzed using SQL.

Business questions included:

* Which products generate the highest sales?
* What are the most frequently purchased products?
* Which categories perform best?
* What is the average purchase amount?
* Which products receive the highest ratings?
* How do customers differ based on purchasing behavior?
* What factors are associated with higher spending?

SQL concepts used:

* `SELECT`
* `WHERE`
* `GROUP BY`
* `ORDER BY`
* Aggregate functions
* `CASE`
* Subqueries
* Joins
* Window functions

### 5. Power BI Dashboard

An interactive Power BI dashboard was created to visualize the key findings.

The dashboard includes:

* Total Customers
* Total Sales / Purchase Amount
* Average Purchase Amount
* Average Rating
* Product & Category Analysis
* Customer Behavior Analysis
* Purchase Frequency
* Payment Method Analysis
* Interactive filters and slicers

### 6. Report

A detailed analytical report was prepared covering:

* Project objective
* Dataset description
* Data cleaning process
* EDA findings
* SQL analysis
* Power BI dashboard
* Key insights
* Business recommendations

### 7. Presentation

A project presentation was created using **Gamma** to communicate the analysis, insights, dashboard findings, and recommendations in a concise format.

---

## 📈 Dashboard

The Power BI dashboard provides an interactive view of customer purchasing behavior.

**Key areas covered:**

* Customer Overview
* Sales & Purchase Analysis
* Product Performance
* Customer Segmentation
* Ratings & Reviews
* Purchase Frequency
* Payment & Subscription Analysis

> Add a screenshot of your Power BI dashboard here for a more professional GitHub presentation.

Example:

`![Power BI Dashboard](images/dashboard.png)`

---

## 🔍 Key Results

The analysis helped identify important patterns in customer purchasing behavior, product performance, and customer preferences.

### Major Insights

* Identified top-performing products and categories.
* Analyzed customer purchasing frequency and spending behavior.
* Compared product ratings and purchase performance.
* Examined the impact of discounts and subscriptions.
* Identified commonly used payment methods.
* Used SQL to answer business-oriented analytical questions.
* Created an interactive Power BI dashboard for decision-making.

---

## 📂 Project Structure

```text
Customer-Behavior-Analytics/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── python/
│   └── customer_behavior_analysis.ipynb
│
├── sql/
│   └── customer_behavior_queries.sql
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   └── project_report.pdf
│
├── presentation/
│   └── project_presentation.pdf
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone <your-github-repository-link>
cd Customer-Behavior-Analytics
```

### 2. Install Python Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Run the Python Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
python/customer_behavior_analysis.ipynb
```

### 4. Run SQL Analysis

Import the cleaned dataset into **MySQL, PostgreSQL, or SQL Server** and execute the queries available in:

```text
sql/customer_behavior_queries.sql
```

### 5. Open Power BI Dashboard

Open the `.pbix` file using **Microsoft Power BI Desktop**.

```text
powerbi/customer_behavior_dashboard.pbix
```

---

## 🎯 Project Objective

The main objective of this project is to demonstrate an end-to-end **Data Analytics workflow** by combining:

**Python → EDA → Data Cleaning → SQL → Power BI → Report → Presentation**

This project demonstrates practical skills in **data preparation, exploratory analysis, SQL querying, data visualization, and business insight generation**.

---

## 👩‍💻 Skills Demonstrated

* Python
* Pandas
* NumPy
* Exploratory Data Analysis
* Data Cleaning
* SQL
* MySQL / PostgreSQL / SQL Server
* Power BI
* Data Visualization
* Business Analysis
* Report Writing
* Data Storytelling

---

## 📌 Conclusion

This project demonstrates how raw customer data can be transformed into meaningful business insights through a structured analytics process.

The combination of **Python, SQL, and Power BI** provides a complete workflow for analyzing customer behavior and supporting data-driven decision-making.
