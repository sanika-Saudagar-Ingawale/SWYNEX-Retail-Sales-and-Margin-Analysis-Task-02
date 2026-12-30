# 📊 Retail Sales and Margin Analysis

## SWYNEX Technologies – Data Analytics Internship

**Task 2: Analyze Sales and Margins**

### 📌 Project Overview

This project focuses on analysing simulated retail transaction data to understand sales performance, profitability, and return rates.

The analysis was performed using Python and its data analysis libraries to calculate important business KPIs, identify sales trends, and generate meaningful visualizations.

### 🎯 Objectives

- Analyze retail sales and profit margins.
- Calculate important business KPIs.
- Perform region-wise and category-wise sales analysis.
- Identify monthly sales trends.
- Validate transaction records and reconcile totals.
- Document assumptions and analysis decisions.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Microsoft Excel

### 📂 Project Structure

```text
Retail-Sales-Margin-Analysis/
│
├── retail-sales-raw.csv
├── data-dictionary.csv
├── kpi-definitions.pdf
├── analysis-template.xlsx
├── validation-template.csv
│
├── Task2_Retail_Sales_Margin_Analysis.ipynb
│
└── task2_outputs/
    ├── cleaned_data.csv
    ├── quarantined_records.csv
    ├── region_analysis.csv
    ├── category_analysis.csv
    ├── monthly_analysis.csv
    ├── validation_report.csv
    ├── assumptions.csv
    └── Retail_Sales_Margin_Report.xlsx
```

### 📊 Key Activities Performed

**1. Data Loading and Exploration**
- Loaded retail transaction data using Pandas.
- Examined dataset structure and data types.
- Identified missing values and duplicate records.

**2. Data Cleaning**
- Removed duplicate records.
- Handled missing and invalid values.
- Standardized region and category names.
- Separated invalid records into quarantine files.

**3. KPI Calculations**
- Net Sales = Quantity × Unit Price
- Gross Profit = Net Sales − Total Cost
- Gross Margin (%) = Gross Profit / Net Sales × 100
- Return Rate (%) = Returned Valid Transactions / All Valid Transactions × 100

**4. Sales and Margin Analysis**
- Region-wise sales analysis.
- Category-wise profit analysis.
- Monthly sales trend analysis.
- Gross margin analysis.

**5. Data Visualization**
- Created bar charts for regional sales.
- Visualized category-wise gross profit.
- Created monthly sales trend charts.

**6. Validation and Reporting**
- Validated cleaned transaction records.
- Reconciled transaction counts and financial totals.
- Recorded assumptions and decisions.
- Exported results into CSV and Excel reports.

### 📈 Expected Project Outcomes

- Better understanding of retail sales performance.
- Identification of profitable product categories.
- Comparison of regional sales performance.
- Understanding of gross profit and margin percentages.
- Insights into monthly sales trends and product returns.

### 📁 Deliverables

- Jupyter Notebook containing the complete analysis.
- Cleaned transaction dataset.
- Quarantined records.
- Sales and margin analysis reports.
- Data validation evidence.
- Excel summary report.

### ⚙️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

**Step 2:** Navigate to the project folder.

```bash
cd Retail-Sales-Margin-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib openpyxl
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open the Task 2 notebook and run all cells.

### 📝 Assumptions and Limitations

- The analysis uses the supplied simulated retail dataset.
- Exact duplicate records are removed.
- Invalid records are quarantined instead of using guessed values.
- Returned transactions are excluded from net sales and gross profit calculations.
- Return rate is calculated using all valid transactions.
- Currency units are not specified in the supplied dataset.

### 🎓 Learning Outcomes

Through this task, I improved my practical understanding of Python, data cleaning, KPI calculations, data validation, business analysis, and data visualization.

### 🙏 Acknowledgement

I would like to thank **SWYNEX Technologies** for providing this opportunity to work on practical Data Analytics tasks and improve my technical skills.

---

**Project:** Retail Sales and Margin Analysis  
**Internship:** Data Analytics Internship  
**Organization:** SWYNEX Technologies

#DataAnalytics #Python #RetailAnalytics #Pandas #NumPy #Matplotlib #JupyterNotebook
