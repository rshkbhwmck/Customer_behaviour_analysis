# Customer Shopping Behavior Analysis

## Overview
This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, and sales trends. It uses Python for data exploration and cleaning, PostgreSQL for SQL-based analysis, and Power BI to create an interactive dashboard for presenting key insights.

## Dataset
The dataset contains customer shopping information, including details about:
- Customer demographics
- Product categories
- Purchase amounts
- Shopping frequency
- Discounts and promotions
- Payment methods
- Customer purchase preferences

## Tools & Technologies
- **Python:** Data analysis and preprocessing
- **Jupyter Notebook:** Writing and executing Python code
- **Pandas & NumPy:** Data manipulation and cleaning
- **Matplotlib & Seaborn:** Exploratory Data Analysis (EDA)
- **PostgreSQL:** Database management and SQL queries
- **Power BI:** Interactive dashboard development

## Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Examined the dataset structure, columns, and data types.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer purchasing patterns.
- Identified trends and relationships within the dataset.
- Used visualizations to understand customer behavior.

### 3. Data Cleaning
- Checked for missing and duplicate values.
- Handled data inconsistencies.
- Prepared the dataset for further analysis.

### 4. SQL Analysis
- Imported the cleaned dataset into PostgreSQL.
- Performed SQL queries to analyze customer behavior.
- Used filtering, grouping, aggregate functions, and subqueries to extract insights.

### 5. Power BI Dashboard
- Connected the analyzed data to Power BI.
- Created interactive visualizations and charts.
- Presented important business metrics and customer shopping trends.

## Dashboard
The Power BI dashboard provides a visual overview of customer shopping behavior, helping users understand purchasing trends and customer preferences.

**Dashboard Preview:**

<img width="1325" height="712" alt="dashboard_preview" src="https://github.com/user-attachments/assets/ec432683-f2c2-4c81-b427-a2269f6346cf" />

## Key Results
- Identified important customer purchasing patterns.
- Analyzed sales and spending trends across different categories.
- Explored the relationship between discounts and purchasing behavior.
- Extracted useful insights using PostgreSQL queries.
- Presented the findings through an interactive Power BI dashboard.

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/rshkbhwmck/Customer_behaviour_analysis.git
   ```

2. Navigate to the project folder:
   ```bash
   cd Customer-Shopping-Behavior-Analysis
   ```

3. Install the required Python libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
   ```

4. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

5. Run the notebook to explore, clean, and analyze the dataset.

6. Import the cleaned dataset into PostgreSQL and execute the provided SQL queries.

7. Open the Power BI `.pbix` file to explore the interactive dashboard.

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── dataset/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── CSB.ipynb
│
├── sql/
│   └── csbPostgresSQL.sql
│
├── dashboard/
│   └── csb.pbix
├── images/
│   └── dashboard_preview.png
│
└── README.md
```

## Author
**Rashika Bhowmick**

Data Analytics Project | Python | PostgreSQL | Power BI
