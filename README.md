# 📊 ShopMaroc Sales Data Analysis – Pandas

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)
![Jupyter](https://img.shields.io/badge/Environment-Jupyter%20Notebook-orange?logo=jupyter)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?logo=googlecolab)

## 📌 Overview

This repository contains the practical work (TP1) for **M116 – Data Analytics & Advanced Visualization**.

The project focuses on discovering and practicing **Pandas**, a powerful Python library for data manipulation and analysis.

Using a fictional Moroccan e-commerce dataset called **ShopMaroc**, the objective is to explore, clean, analyze, and visualize sales data from 2025.

## 🎯 Learning Objectives

- Import and explore CSV datasets using Pandas.
- Understand DataFrames, rows, columns, and data types.
- Detect and handle missing values and duplicate records.
- Select and filter specific data.
- Sort and manipulate datasets.
- Calculate sales indicators and statistics.
- Group data using `groupby()`.
- Create visualizations using Pandas and Matplotlib.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive development environment |
| Google Colab | Cloud-based notebook execution |

## 📂 Project Structure

```text

TP1-Pandas/
│
├── M116_TP1_etudiant.ipynb
├── ventes_tp1.csv
└── README.md
```

## 📚 Practical Work Contents

### 1. Data Import
- Import Pandas.
- Load the CSV dataset.
- Display the first and last records.

### 2. Data Exploration
- Inspect dataset dimensions.
- Explore column names and data types.
- Generate descriptive statistics.

### 3. Data Cleaning
- Identify missing values.
- Detect duplicate records.
- Remove duplicates.
- Recalculate missing unit prices.

### 4. Data Selection
- Select individual and multiple columns.
- Count unique cities.
- Count orders by category.

### 5. Data Filtering and Sorting
- Filter orders by city.
- Identify high-value orders.
- Apply multiple filtering conditions.
- Sort orders by sales amount.

### 6. Statistical Analysis
- Calculate total revenue.
- Calculate average order value.
- Calculate total quantities sold.
- Analyze revenue by city.

### 7. Data Grouping
- Calculate revenue by category.
- Calculate revenue by city.
- Compare average order values between cities.

### 8. Data Visualization
- Create bar charts.
- Visualize revenue by category and city.
- Analyze monthly revenue using line charts.

### 9. Bonus
- Identify the most profitable products.
- Display the top 5 products using horizontal bar charts.

## 📈 Key Results

The cleaned dataset and analysis produce the following results:

| Metric | Result |
|---|---:|
| Original records | 2,403 |
| Records after cleaning | 2,400 |
| Number of columns | 8 |
| Total revenue | 1,453,303 MAD |
| Average order value | 605.5 MAD |
| Number of cities | 12 |
| Top-performing category | High-tech |
| Revenue of top category | 718,837 MAD |
| Top-performing city | Casablanca |
| Revenue of top city | 332,015 MAD |
| Best-performing month | September |
| September revenue | 154,754 MAD |

## 🚀 Getting Started

### Requirements

- Python 3.x
- Pandas
- Matplotlib
- Jupyter Notebook or Google Colab

### Run with Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Import `M116_TP1_etudiant.ipynb`.
3. Upload `ventes_tp1.csv` using the Files panel.
4. Execute the notebook cells from top to bottom.

### Run Locally

Install the required libraries:

```bash
pip install pandas matplotlib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and execute the cells.

## 🎓 Academic Context

- **Module:** M116 – Data Analytics & Advanced Visualization
- **Practical Work:** PT1 – Pandas discovering

## 👩‍💻 Author

**Mohamed Massati**


GitHub: [@MohamedMassati](https://github.com/MohamedMassati)

---

⭐ This repository documents my practical learning journey in Python data analysis and visualization.
