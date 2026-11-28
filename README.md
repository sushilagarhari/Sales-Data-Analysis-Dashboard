Sales Data Analysis Dashboard

📊 Project Overview

This project focuses on analyzing sales data using Python to identify insights related to product categories, regions, and sub-categories. The analysis helps understand sales performance and provides meaningful insights through data visualization.

The project uses Pandas, NumPy, Matplotlib, and Seaborn to explore, analyze, and visualize sales data.

🎯 Objectives

- Analyze sales performance across different product categories.
- Compare sales across different regions.
- Identify the top 10 sub-categories based on total sales.
- Estimate profit based on an assumed profit margin.
- Visualize business insights using charts.

📁 Dataset

The dataset contains 9,800 records and 18 columns, including:

- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales

The dataset is used to analyze sales performance across products, customers, and geographical regions.

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

🔍 Project Workflow

1. Data Loading

Loaded the sales dataset using Pandas and examined the initial records to understand the structure of the data.

2. Data Exploration

- Checked dataset dimensions.
- Examined column names and data types.
- Identified missing values.
- Reviewed the first few rows of the dataset.

3. Sales Analysis

Performed the following analyses:

- Category-wise sales analysis.
- Region-wise sales analysis.
- Top 10 sub-categories by total sales.

4. Profit Estimation

Since the dataset does not contain an actual profit column, an estimated profit column was generated using a randomly assigned profit margin between 10% and 30%.

Profit was estimated using:

"Profit = Sales × Random Profit Margin"

This analysis was performed to demonstrate profit-based analysis and visualization.

5. Data Visualization

Created visualizations to understand sales and estimated profit performance:

- Total sales by category.
- Total sales by region.
- Top 10 sub-categories by sales.
- Estimated profit by category.
- Estimated profit by region.

📈 Key Analysis

- Compared sales performance across product categories.
- Analyzed sales contribution from different regions.
- Identified the top-performing sub-categories based on sales.
- Compared estimated profits across categories and regions.

Estimated Profit by Category

Category| Estimated Profit
Technology| 164,066.86
Furniture| 142,115.06
Office Supplies| 137,633.09

Estimated Profit by Region

Region| Estimated Profit
West| 142,832.54
East| 132,205.72
Central| 94,293.39
South| 74,483.36

«Note: Profit figures are estimated and do not represent actual dataset profit values.»

📂 Project Files

- "sales_data_analysis.ipynb" – Jupyter Notebook containing data analysis, calculations, and visualizations.
- "train.csv" – Sales dataset used for analysis.
- "README.md" – Project documentation.

🚀 How to Run the Project

1. Clone the repository:
   
   git clone https://github.com/sushilagarhari/Sales-Data-Analysis-Dashboard.git

2. Navigate to the project directory.

3. Install the required libraries:
   
   pip install pandas numpy matplotlib seaborn

4. Open the Jupyter Notebook:
   
   jupyter notebook

5. Open "sales_data_analysis.ipynb" and run the cells.

Alternatively, open the notebook directly in Google Colab.

💡 Skills Demonstrated

- Data Analysis
- Data Exploration
- Data Aggregation using Pandas
- Data Visualization
- NumPy
- Python Programming
- Business Insights
- Exploratory Data Analysis (EDA)

👨‍💻 Author

Sushil Agarhari

- GitHub: https://github.com/sushilagarhari
- LinkedIn: https://linkedin.com/in/sushil-agarhari-988437359/
