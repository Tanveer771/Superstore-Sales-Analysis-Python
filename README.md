# Superstore-Sales-Analysis-Python
Python-based sales data analysis using Pandas and Matplotlib, covering data cleaning, exploratory data analysis, business metrics and data visualization.

## Project Overview

This project focuses on analysing Superstore sales data using Python. The objective is to explore sales performance, identify business trends, examine product and regional performance, and extract meaningful insights from the dataset.

The analysis is performed using a Jupyter Notebook, with Pandas for data manipulation and analysis and Matplotlib for data visualization.

## Project Files

- [Sales Analysis Notebook](sales_project.ipynb) – Contains the complete Python code, analysis, calculations, and visualizations.
- [Sales Dataset](superstore_sales.csv) – CSV file containing the sales records used in this project.

## Dataset Information

The dataset contains 500 sales records and 14 columns.

The dataset includes the following fields:

- Order ID
- Order Date
- Customer Name
- City
- Region
- Category
- Product
- Quantity
- Unit Price
- Discount
- Payment Mode
- Sales
- Cost
- Profit

The data covers the period from January 2026 to December 2026.

## Tools and Libraries Used

- Python
- Jupyter Notebook
- Pandas – Data loading, manipulation, grouping, aggregation, and analysis.
- Matplotlib – Creating charts and visualizing sales trends.

## Project Workflow

### 1. Data Loading
- Imported the CSV dataset using Pandas.
- Loaded the data into a DataFrame.

### 2. Data Inspection
- Examined the first and last five records.
- Checked the number of rows and columns.
- Reviewed column names and data types.
- Inspected missing values and duplicate records.

### 3. Data Preparation and Feature Creation
- Converted the Order Date column into a datetime format.
- Created Year, Month, and Month Name columns.
- Calculated Profit Margin as a percentage of sales.

### 4. Exploratory Data Analysis (EDA)

Performed business and sales analysis covering:

- Total Sales
- Total Profit
- Total Orders
- Average Sales
- Category-wise Sales
- Category-wise Sales, Profit, and Quantity
- Region-wise Sales and Profit
- Top 10 Products by Sales
- Monthly Sales Analysis
- City-wise Sales
- Category-wise Sales by Region using a Pivot Table

## Key Business Metrics

| Metric | Result |
|---|---:|
| Total Sales | 16,713,600 |
| Total Profit | 4,163,399.83 |
| Total Orders | 500 |
| Average Sales | 33,427.20 |

## Data Visualization Using Matplotlib

The project includes the following visualizations:

1. Monthly Sales Trend – Line Chart
2. Category-wise Sales – Bar Chart
3. Top 10 Products by Sales – Horizontal Bar Chart
4. Region-wise Sales Distribution – Pie Chart
5. Sales vs Profit Analysis – Scatter Plot
6. Sales and Profit Comparison – Scatter Plot

These visualizations help identify sales patterns, compare business performance, and understand relationships between different variables.

## Key Findings

Based on the analysis:

- Furniture recorded the highest category-wise sales, followed by Electronics and Clothing.
- The South region generated the highest total sales among the four regions.
- Monitor was the highest-selling product by total sales.
- May recorded the highest monthly sales.
- Noida recorded the highest city-wise sales.
- The dataset contains 500 unique orders and no missing or duplicate records.

## Skills Demonstrated

- Python Programming
- Data Loading and Inspection
- Data Cleaning Checks
- Data Manipulation
- Exploratory Data Analysis (EDA)
- GroupBy and Aggregation
- Pivot Table Analysis
- Date and Time Operations
- Feature Creation
- Data Visualization
- Business Data Analysis

## How to Run This Project

1. Download the Jupyter Notebook and CSV dataset from this repository.
2. Install Python and Jupyter Notebook, or use JupyterLab.
3. Install the required libraries:
   `pip install pandas matplotlib`
4. Keep the notebook and CSV dataset in the same folder.
5. Open `sales_project.ipynb` in Jupyter Notebook or JupyterLab.
6. Run the notebook cells sequentially to reproduce the analysis and visualizations.

## Project Objective

The objective of this project is to demonstrate the practical application of Python in sales data analysis, exploratory data analysis, business reporting, and data visualization.

This project is part of my Data Analytics portfolio and reflects my practical application of Python for analysing business data.

---

**Technologies:** Python | Pandas | Matplotlib | Jupyter Notebook
