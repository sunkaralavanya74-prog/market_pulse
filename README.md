#  MarketPulse – Amazon E-commerce Pricing Analysis

# Project Overview

MarketPulse is an end-to-end data analytics project focused on analyzing Amazon product pricing, discount strategies, product ratings, and customer engagement patterns.

The project uses Python for data cleaning and exploratory data analysis, Microsoft Excel for pivot tables and charts, and Power BI to create an interactive dashboard that presents meaningful business insights.

##  Project Objectives

- Analyze product pricing and discount strategies.
- Explore product category-wise pricing patterns.
- Understand the relationship between discounts and product ratings.
- Analyze customer engagement using product rating counts.
- Identify potentially over-discounted products.
- Present key findings through an interactive Power BI dashboard.

##  Dataset Information

- **Dataset:** Amazon Sales Dataset (Kaggle)
- **Original Dataset:** 1,465 rows × 16 columns
- **Uploaded Processed Dataset:** 1,348 rows × 13 columns
- **Data Type:** E-commerce product-level data

**Important Note:** The dataset does not contain actual units sold or sales transactions. The `rating_count` column is used as a customer engagement and review-activity indicator, not as a measure of actual sales.

##  Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Python notebook environment |
| Microsoft Excel | Pivot tables and charts |
| Power BI | Interactive dashboard development |

##  Project Workflow

### 1. Data Cleaning & Exploratory Data Analysis – Python

- Loaded and inspected the dataset using Pandas.
- Examined dataset dimensions, column information, and data types.
- Checked missing values and duplicate product records.
- Cleaned price and discount-related columns.
- Removed currency symbols and commas from price values.
- Converted string columns into appropriate numeric formats.
- Created new features such as `discount_amount`, `discount_band`, and `price_band`.
- Performed category-wise analysis using GroupBy and aggregation.
- Analyzed pricing, discount percentages, ratings, and rating counts.
- Used mean, median, and correlation analysis to explore data patterns.
- Applied conditional filtering to identify potentially over-discounted products.
- Created visualizations using Matplotlib and Seaborn.
- Exported cleaned data and analysis results into CSV files.

### 2. Data Analysis – Microsoft Excel

- Imported the cleaned dataset into Excel.
- Created pivot tables for summarizing product information.
- Analyzed category-wise pricing and discount patterns.
- Created pivot charts to communicate important findings.
- Used Excel visualizations to support the analysis.

### 3. Dashboard Development – Power BI

- Imported the analyzed data into Power BI.
- Designed a clean and interactive dashboard.
- Created KPI cards to highlight important metrics.
- Used charts to visualize pricing, discounts, and ratings.
- Organized dashboard visuals to communicate key findings clearly.

## Key Analysis Areas

- Product category distribution.
- Actual price vs. discounted price.
- Category-wise median discount.
- Discount percentage analysis.
- Discount bands and product ratings.
- Customer review activity through rating counts.
- Relationship between discounts and customer engagement.
- Identification of potentially over-discounted products.

##  Key Insights

- Explored differences in pricing and discount strategies across product categories.
- Identified variations in median discount percentages.
- Examined the relationship between discount levels and product ratings.
- Compared customer review activity across discount bands.
- Identified products with high discounts and comparatively low rating counts for further investigation.

##  Power BI Dashboard

Add your actual Power BI dashboard screenshot below.

![MarketPulse Dashboard](PowerBI/dashboard.png)

##  Project Structure

```text
MarketPulse/
│
├── Dataset/
│   ├── amazon.csv
│   └── amazon_cleaned.csv
│
├── Python/
│   └── Untitled15.ipynb
│
├── Excel/
│   └── Amazon_Analysis.xlsx
│
├── PowerBI/
│   ├── MarketPulse_Dashboard.pbix
│   └── dashboard.png
│
└── README.md
```

##  How to Explore the Project

### Python
1. Open the Python notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries:

```bash
pip install pandas matplotlib seaborn
```

3. Upload the dataset.
4. Run the notebook cells to explore data cleaning and analysis.

### Excel
1. Open the Excel workbook.
2. Explore the pivot tables and charts.

### Power BI
1. Open the `.pbix` file using Power BI Desktop.
2. Explore the dashboard and its visualizations.

## Conclusion

MarketPulse demonstrates a practical data analytics workflow using Python, Excel, and Power BI. The project transforms raw e-commerce product data into meaningful insights through data cleaning, exploratory data analysis, Excel reporting, and interactive dashboard development.

---

**Project Category:** Data Analytics  
**Author:** Lavanya Sunkara
