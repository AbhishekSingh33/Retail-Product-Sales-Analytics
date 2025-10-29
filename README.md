# 🛒 Retail Product Sales Analytics

## 📘 Overview
This project focuses on **analyzing retail product sales data** to uncover insights and trends that drive smarter business decisions.  
Through **Exploratory Data Analysis (EDA)**, the notebook identifies sales patterns, top-performing products, and customer behavior — enabling data-driven sales and marketing strategies.

The project is developed using **Python** in **Google Colab** and **VS Code** environments.

---

## 🎯 Objectives
- Perform comprehensive **EDA (Exploratory Data Analysis)** on retail product sales data.  
- Identify **key sales trends, revenue drivers,** and **customer purchase patterns**.  
- Analyze **seasonal, regional,** and **category-based performance**.  
- Generate **actionable business insights** to improve decision-making.

---

## 📂 Dataset Description
The dataset file is named **`data.csv`**, which includes transactional-level retail data.

| Column Name | Description |
|--------------|-------------|
| `Product_ID` | Unique ID for each product |
| `Product_Category` | Category or segment of the product |
| `Region` | Region or market where the sale occurred |
| `Date` | Date of transaction |
| `Quantity` | Number of units sold |
| `Unit_Price` | Price per item |
| `Total_Sales` | Total revenue (Quantity × Unit_Price) |

> 📝 *Note: Column names and content may vary depending on dataset structure.*

---

## 🧠 Project Workflow

### 1. Data Import & Cleaning
- Loaded data using **pandas**.  
- Handled **missing values, duplicates,** and **incorrect formats**.  
- Converted **date columns** to `datetime` format for time-based analysis.

### 2. Exploratory Data Analysis (EDA)
- Generated **statistical summaries** and overview of data distribution.  
- Analyzed **sales trends over time** and **product performance**.  
- Identified **regional differences** and **seasonal spikes**.  

### 3. Data Visualization
Visualized insights using:
- **Matplotlib** → Line plots, bar charts, pie charts  
- **Seaborn** → Correlation heatmaps, distribution and box plots  

### 4. Insights & Business Recommendations
- Highlighted **top-performing products** and **high-revenue regions**.  
- Suggested improvements for **inventory and marketing planning**.  

---

## 🧰 Tools & Technologies Used

| Tool / Library | Purpose |
|----------------|----------|
| **Python** | Programming language |
| **Pandas** | Data manipulation & cleaning |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Advanced visualization |
| **Google Colab** | Cloud-based notebook execution |
| **VS Code** | Local development environment |

---

## 🚀 How to Run the Project

### ▶ Option 1 — Run in Google Colab
1. Upload these files to your Colab environment:  
   - `Case_Study_2_Retail_Product_Sales_Analytics.ipynb`  
   - `data.csv`  
2. Open the notebook and run all cells sequentially.

### ▶ Option 2 — Run Locally (VS Code or Jupyter)
1. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
