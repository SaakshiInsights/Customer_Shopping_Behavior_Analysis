# Customer Shopping Behavior Analysis

## 1. Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, product performance, and spending trends.

The objective is to transform raw shopping data into meaningful business insights using Python, SQL, and Power BI. The project follows an end-to-end data analytics workflow, from data preparation to visualization and business recommendations.

## 2. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning and analysis |
| Jupyter Notebook | Exploratory Data Analysis (EDA) |
| Pandas & NumPy | Data manipulation and preprocessing |
| MySQL | Database queries and data analysis |
| SQL Server Management Studio (SSMS) | SQL query environment |
| Power BI | Interactive dashboard development |

## 3. Project Workflow

### Step 1: Data Loading
- Imported the customer shopping dataset into Python using Pandas.
- Examined the dataset structure, columns and data types.

### Step 2: Exploratory Data Analysis (EDA)
- Used statistical summaries to understand the dataset.
- Identified customer trends, spending patterns and product preferences.
- Explored relationships between different variables.

### Step 3: Data Cleaning & Preparation
- Checked and handled missing values.
- Standardized column names.
- Reviewed data consistency.
- Created additional features to support analysis.

### Step 4: SQL Analysis
Used SQL queries to explore business-related questions, including:
- Revenue comparison by gender.
- Customer spending and discount usage.
- Top-rated products.
- Shipping method comparisons.
- Subscriber versus non-subscriber analysis.
- Customer segmentation.
- Product performance by category.
- Revenue contribution by age group.

### Step 5: Power BI Dashboard
- Connected the prepared data to Power BI.
- Created KPI cards and interactive visualizations.
- Added slicers to explore customer segments and shopping preferences.
- Designed a dashboard to present key findings clearly.

### Step 6: Project Documentation
- Prepared a project report documenting the analysis process.
- Summarized the findings and business recommendations.

## 4. Power BI Dashboard

The interactive dashboard presents key customer shopping metrics and trends.

**Key Dashboard Components:**
- Total Number of Customers
- Average Purchase Amount
- Average Review Rating
- Subscription Status Distribution
- Revenue by Category
- Sales by Category
- Revenue by Age Group
- Sales by Age Group

**Interactive Filters:**
- Gender
- Subscription Status
- Product Category
- Shipping Type


## 5. Results & Business Insights

The analysis explores important business areas:

- **Customer Behavior:** Understand purchasing patterns across different customer segments.
- **Revenue Trends:** Compare revenue across categories, genders and age groups.
- **Product Performance:** Identify popular and highly rated products.
- **Subscription Analysis:** Examine differences between subscribers and non-subscribers.
- **Discount Strategy:** Understand the relationship between discount usage and customer spending.
- **Customer Retention:** Identify repeat purchasing patterns and opportunities for loyalty programmes.

The findings can help businesses make informed decisions regarding marketing, customer engagement, product positioning and sales strategies.

## 6. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy
   ```

3. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Load the dataset and execute the notebook cells.
5. Import the cleaned dataset into your SQL database.
6. Run the SQL scripts in your configured database environment.
7. Open the Power BI `.pbix` file to explore the interactive dashboard.

*Note: Update database connection details according to your local environment.*

## 7. Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
├── Python/
│   └── Customer_Shopping_Analysis.ipynb
│
├── SQL/
│   └── Analysis_Queries.sql
│
├── PowerBI/
│   └── Customer_Behavior_Dashboard.pbix
│
├── Report/
│   └── Project_Report.pdf
│
└── README.md
```

## 8. Conclusion

This project demonstrates an end-to-end data analytics workflow using Python, SQL, and Power BI. It provided practical experience in preparing data, exploring business questions, performing SQL analysis, and communicating findings through interactive visualizations and structured reporting.

---

Project Focus: Data Analytics | Customer Behavior | Business Intelligence

Author: Saakshi
