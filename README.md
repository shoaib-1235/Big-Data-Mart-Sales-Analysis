# Big-Data-Mart-Sales-Analysis

This project focuses on performing **exploratory data analysis (EDA)** and **data cleaning** on the Big Data Mart dataset using Python. The aim is to uncover insights into product and outlet characteristics that affect sales.

## 🔍 Key Objectives:
- Understand the distribution of product fat content and types.
- Clean and consolidate inconsistent categorical values.
- Extract new categorical features from existing data.
- Visualize trends using pie charts, count plots, and bar graphs.
- Prepare the data for predictive modeling (e.g., sales prediction).

## 📊 Tools & Libraries Used:
- **Pandas** – for data manipulation
- **Matplotlib & Seaborn** – for visualization
- **Plotly** – for interactive plotting
- **NumPy** – for numerical operations

## 📌 Highlights:
- Standardized values like `"LF"`, `"low fat"`, and `"reg"` into consistent categories.
- Created a new feature `item_type_combined` by extracting codes from `Item_Identifier`.
- Labeled `non-consumables` with a custom fat content `"non edible"`.
- Generated insightful visualizations for `Item_Type`, `Item_Fat_Content`, and `Outlet_Identifier`.

## 🚀 How to Run
1. Clone this repository.
2. Open the Jupyter Notebook `_bigdata.ipynb`.
3. Run all cells to explore the data and visualizations.

## 📁 Dataset
This project uses the `bigdatamart_train.csv` dataset, assumed to be in the working directory.

## 📈 Output
Various visualizations showing:
- Distribution of fat content
- Frequency of item types
- Outlet types and identifiers

---

**Author:** [Your Name]  
**Project Type:** EDA, Data Cleaning, Feature Engineering  
**Status:** Completed
