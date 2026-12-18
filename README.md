# Retail Sales Data Analysis with Python

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a retail sales dataset using Python. The goal is to analyze sales performance, profitability, customer segments, product categories, regional performance, and sales trends over time.

Using NumPy, Pandas, and Matplotlib, the project transforms raw retail transaction data into meaningful insights that can help support business decision-making.

## Project Objectives

- Understand and explore the structure of retail sales data.
- Perform data cleaning and validation.
- Analyze overall sales and profit performance.
- Identify high-performing product categories and sub-categories.
- Compare sales and profitability across different regions.
- Examine yearly and monthly sales trends.
- Analyze customer segments and their purchasing behavior.
- Investigate the relationship between discounts and profitability.
- Identify unusual sales values and loss-making transactions.
- Communicate findings through data visualizations.

## Dataset Description

The project uses the Sample Superstore dataset, containing 9,994 transaction records and 21 original columns.

The dataset includes information about:

- Order details and shipping information
- Customer names and segments
- Geographic information
- Product categories and sub-categories
- Sales, quantity, discount, and profit

**Dataset period:** 2014–2017

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computations and statistical analysis |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis environment |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control and project hosting |

## Project Structure

```text
Retail_Sales_Analysis/
│
├── dataset/
│   └── SampleSuperstore.xlsx
│
├── visualizations/
│   ├── box_plot_of_sales_distribution.png
│   ├── distribution_of_sales_values.png
│   ├── monthly_sales_trend(2014-2017).png
│   ├── regional_sales_and_profit_comparison.png
│   ├── relationship_between_discount_and_profit.png
│   ├── sales_vs_profit_category.png
│   ├── total_sales_by_product_quality.png
│   └── yearly_sales_trend(2014-2017).png
│
├── sales_analysis.ipynb
├── final_business_summary.csv
└── README.md
```

*Note: The visualization files should be added after generating and saving the corresponding charts.*

## Analysis Performed

### 1. Data Exploration and Validation
- Examined dataset dimensions, columns, and data types.
- Checked for missing values and duplicate records.
- Generated descriptive statistics.

### 2. Feature Engineering
Created additional features from the order date:
- Year
- Month
- Month Name
- Shipping Days

### 3. Overall Sales Performance
Calculated:
- Total sales
- Total profit
- Total orders
- Total quantity sold
- Average sales per order
- Overall profit margin

### 4. Product and Category Analysis
- Compared sales and profit across product categories.
- Identified top-performing sub-categories.
- Examined category-level performance metrics.

### 5. Regional Analysis
- Compared sales and profit across four regions.
- Examined regional profit margins and order volumes.

### 6. Time-Based Analysis
- Analyzed yearly sales and profit.
- Calculated year-over-year sales growth.
- Compared monthly sales performance.

### 7. Customer Segment Analysis
- Compared Consumer, Corporate, and Home Office segments.
- Examined sales, profit, customer counts, and profit margins.

### 8. Discount and Profit Analysis
- Examined different discount levels.
- Compared total sales and profit by discount.
- Calculated the correlation between discount and profit.

### 9. Advanced NumPy Analysis
- Calculated percentiles.
- Used the Interquartile Range (IQR) method to identify potential outliers.
- Identified profitable and loss-making transactions.

### 10. Data Visualization
Created different visualizations to communicate findings and patterns.

## Key Business Findings

The analysis produced the following overall results:

| Metric | Result |
|---|---:|
| Total Sales | $2,297,201.00 |
| Total Profit | $286,397.00 |
| Total Orders | 5,009 |
| Total Quantity Sold | 37,873 |
| Average Sales per Order | $458.61 |
| Overall Profit Margin | 12.47% |

### Additional Insights

- 2017 recorded the highest yearly sales and profit.
- November had the highest combined monthly sales.
- February had the lowest combined monthly sales.
- The Consumer segment generated the highest total sales and profit.
- Home Office achieved the highest profit margin among the three customer segments.

## Business Recommendations

Based on the findings, the following recommendations can be considered:

1. Focus on maintaining profitable relationships with Home Office customers.
2. Investigate opportunities to improve the Consumer segment's profit margin.
3. Prepare inventory and marketing strategies for months with higher sales demand.
4. Investigate the sales decline observed in 2015.
5. Monitor discount strategies to understand their relationship with profitability.

## How to Run the Project

### Prerequisites

Make sure Python is installed on your computer.

Install the required libraries:

```bash
pip install numpy pandas matplotlib openpyxl jupyter
```

### Steps

1. Clone the repository:

```bash
git clone https://github.com/saeeda-cse/Retail_Sales_Analysis-.git
```

2. Navigate to the project directory:

```bash
cd Retail_Sales_Analysis
```

3. Open the project in Visual Studio Code.

4. Open `sales_analysis.ipynb`.

5. Make sure the dataset is available inside the `dataset` folder.

6. Select your Python kernel and run the notebook cells.

## Learning Outcomes

Through this project, I gained practical experience in:

- Python-based data analysis.
- Data manipulation using Pandas.
- Numerical computation using NumPy.
- Statistical exploration and outlier detection.
- Data visualization using Matplotlib.
- Extracting meaningful business insights from real-world-style datasets.
- Organizing and documenting a data analysis project.

## Author

**Saeeda**

Computer Science and Engineering Student

Metropolitan University

## Acknowledgements

Dataset: Sample Superstore dataset, used for educational and analytical purposes.