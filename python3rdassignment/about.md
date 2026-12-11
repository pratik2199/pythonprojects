# 🐍 TATA NEU Sales Data Analysis Using Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter" />
  <img src="https://img.shields.io/badge/Questions-36-success" />
  <img src="https://img.shields.io/badge/Project-Completed-brightgreen" />
</p>

## 📌 Project Overview

This project focuses on analyzing sales transaction data using **Python and Pandas**.

The assignment uses two datasets, `TATA_TB1` and `TATA_TB2`, containing sales transactions, customer details, geographical information, product details, sales amounts, profits, and order quantities.

The main objective is to extract meaningful business insights by performing data cleaning, data manipulation, aggregation, filtering, sorting, merging, ranking, and dynamic reporting.

This project consists of **36 practical Python questions and solutions**, demonstrating how Python can be used for business data analysis and decision-making.

## 🎯 Project Objectives

- Analyze sales transaction records from two datasets.
- Calculate unique customers, products, countries, states, regions, and cities.
- Identify total sales, profit, and order quantities.
- Analyze sales and profitability by product category and subcategory.
- Identify top-performing products and customers.
- Analyze geographical sales performance.
- Calculate year-wise sales and profit.
- Rank customers based on sales performance.
- Identify customers' most preferred products.
- Develop reusable Python functions for dynamic business analysis.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Pandas | Data manipulation and analysis |
| Jupyter Notebook | Interactive coding environment |
| NumPy | Numerical operations |

## 📂 Dataset Information

The project uses two datasets:

**1. TATA_TB1**

Contains customer, order, and geographical information.

**2. TATA_TB2**

Contains product, category, sales, profit, and order quantity information.

Both datasets are connected using the common `OrderID` column.

### Important Columns

| Dataset | Important Columns |
|---|---|
| TATA_TB1 | OrderID, OrderDate, CustomerName, Region, Country, State, City, Segment |
| TATA_TB2 | OrderID, ProductName, Category, SubCategory, Sales, Profit, OrderQuantity, ShipMode |

## ⚙️ Python Setup & Data Loading

```python
import pandas as pd
import numpy as np

# Load datasets
tata_tb1 = pd.read_csv("TATA_TB1.csv", encoding="utf-8")
tata_tb2 = pd.read_csv("TATA_TB2.csv", encoding="utf-8")

# Merge datasets
tata_data = pd.merge(
    tata_tb1,
    tata_tb2,
    how="inner",
    on="OrderID"
)
```

---

# 📊 Assignment Questions & Solutions

## Section 1: Data Exploration & Basic Analysis

### Q1. Calculate the Total Records in Both Tables

```python
print("TATA_TB1 Records:", tata_tb1.shape)
print("TATA_TB2 Records:", tata_tb2.shape)

total_records = len(tata_tb1) + len(tata_tb2)
print("Total Records:", total_records)
```

**Output:**
- TATA_TB1: 4,117 rows × 12 columns
- TATA_TB2: 8,047 rows × 8 columns
- Combined record count: 12,164

### Q2. Calculate the Total Unique Count of Customers

```python
tata_tb1[["CustomerName"]].nunique()
```

**Output:** 792 Unique Customers

### Q3. Find the Oldest and Latest Order Dates

```python
tata_tb1.agg(
    Oldest_Order_Date=("OrderDate", "min"),
    Latest_Order_Date=("OrderDate", "max")
)
```

**Output:**

| Metric | Date |
|---|---|
| Oldest Order Date | 2011-01-01 |
| Latest Order Date | 2014-12-31 |

### Q4. Find All Unique Years

```python
tata_tb1["OrderDate"] = pd.to_datetime(tata_tb1["OrderDate"])

tata_tb1["Year"] = tata_tb1["OrderDate"].dt.year

tata_tb1["Year"].unique()
```

**Output:** 2011, 2012, 2013, 2014

### Q5. Find the Number of Regions and Display Region Names

```python
print("Total Regions:", tata_tb1["Region"].nunique())

print("Region Names:")
print(tata_tb1["Region"].unique())
```

**Output:** 3 Regions

- North
- Central
- South

### Q6. Find the Number of Countries and Display Country Names

```python
print("Total Countries:", tata_tb1["Country"].nunique())

print(tata_tb1["Country"].unique())
```

**Output:** 15 Countries

Sweden, United Kingdom, France, Italy, Austria, Spain, Germany, Netherlands, Denmark, Belgium, Norway, Portugal, Switzerland, Ireland, Finland.

### Q7. Find the Number of States and Display State Names

```python
print("Total States:", tata_tb1["State"].nunique())

print(tata_tb1["State"].unique())
```

**Output:** 127 Unique States

### Q8. Find the Number of Cities and Display City Names

```python
print("Total Cities:", tata_tb1["City"].nunique())

print(tata_tb1["City"].unique())
```

**Output:** 999 Unique Cities

### Q9. Calculate the Total Count of Products

```python
tata_tb2["ProductName"].nunique()
```

**Output:** 1,810 Unique Products

### Q10. Calculate Total Sales, Total Profit and Total Order Quantity

```python
tata_tb2[["Sales", "Profit", "OrderQuantity"]].sum()
```

**Output:**

| Business Metric | Total |
|---|---:|
| Sales | 2,348,482 |
| Profit | 283,240 |
| Order Quantity | 30,354 |

---

## Section 2: Category & Product Analysis

### Q11. Calculate Total Sales and Order Quantity by Category

Sort the results from highest to lowest sales.

```python
tata_tb2.groupby("Category")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_OrderQty=("OrderQuantity", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:**

| Category | Total Sales | Order Qty |
|---|---:|---:|
| Technology | 886,015 | 5,811 |
| Office Supplies | 823,658 | 19,902 |
| Furniture | 638,809 | 4,641 |

### Q12. Calculate Total Profit and Order Quantity by Category

```python
tata_tb2.groupby("Category")\
    .agg(
        Total_Profit=("Profit", "sum"),
        Total_OrderQty=("OrderQuantity", "sum")
    )\
    .sort_values("Total_Profit", ascending=False)\
    .reset_index()
```

**Output:**

| Category | Total Profit | Order Qty |
|---|---:|---:|
| Office Supplies | 124,952 | 19,902 |
| Technology | 108,554 | 5,811 |
| Furniture | 49,734 | 4,641 |

### Q13. Find Subcategories Having Total Sales Greater Than 100,000

```python
tata_tb2.groupby("SubCategory")\
    .agg(
        Total_Sales=("Sales", "sum")
    )\
    .query("Total_Sales > 100000")\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Key Results:**

| Subcategory | Total Sales |
|---|---:|
| Bookcases | 294,396 |
| Copiers | 290,081 |
| Phones | 282,559 |
| Storage | 272,489 |
| Appliances | 209,900 |
| Chairs | 186,698 |
| Machines | 182,066 |
| Accessories | 131,309 |
| Art | 127,184 |

### Q14. Find Products Having Total Profit Greater Than 2,500

```python
tata_tb2.groupby("ProductName")\
    .agg(
        Total_Profit=("Profit", "sum")
    )\
    .query("Total_Profit > 2500")\
    .sort_values("Total_Profit", ascending=False)\
    .reset_index()
```

**Top Results:**

| Product | Total Profit |
|---|---:|
| Nokia Smart Phone, Full Size | 7,583 |
| Hoover Stove, Red | 6,139 |
| Hamilton Beach Stove, Silver | 5,778 |
| SAFCO Executive Leather Armchair, Black | 4,324 |
| Safco Classic Bookcase, Metal | 4,183 |
| Cisco Smart Phone, with Caller ID | 4,055 |

### Q15. Calculate Total Sales and Profit for Office Supplies

```python
tata_tb2.query("Category == 'Office Supplies'")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )
```

**Output:**

- Total Sales: 823,658
- Total Profit: 124,952

### Q16. Calculate Sales and Profit for Furniture – Tables and Bookcases

```python
tata_tb2.query(
    "Category == 'Furniture' and SubCategory in ['Tables', 'Bookcases']"
)\
.agg(
    Total_Sales=("Sales", "sum"),
    Total_Profit=("Profit", "sum")
)
```

**Output:**

- Total Sales: 383,874
- Total Profit: 22,924

### Q17. Calculate Sales and Profit for Technology – Accessories, Copiers and Phones

```python
tata_tb2.query(
    "Category == 'Technology' and SubCategory in ['Accessories', 'Copiers', 'Phones']"
)\
.agg(
    Total_Sales=("Sales", "sum"),
    Total_Profit=("Profit", "sum")
)
```

**Output:**

- Total Sales: 703,949
- Total Profit: 97,236

---

## Section 3: Geographical & Customer Analysis

### Q18. Calculate Total Sales and Profit by Region and Segment

Sort sales from highest to lowest.

```python
tata_data.groupby(["Region", "Segment"])\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:**

| Region | Segment | Total Sales | Total Profit |
|---|---|---:|---:|
| Central | Consumer | 701,892 | 82,146 |
| Central | Corporate | 396,437 | 52,115 |
| North | Consumer | 267,955 | 35,686 |
| South | Consumer | 266,435 | 29,615 |
| Central | Home Office | 216,924 | 23,375 |
| South | Corporate | 177,709 | 13,647 |
| North | Corporate | 163,991 | 26,872 |
| North | Home Office | 84,033 | 8,881 |
| South | Home Office | 73,106 | 10,903 |

### Q19. Calculate Total Sales and Profit by Country, State and City

```python
tata_data.groupby(["Country", "State", "City"])\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:** 1,001 rows × 5 columns

**Top Performing Cities:**

| Country | State | City | Total Sales |
|---|---|---|---:|
| United Kingdom | England | London | 69,230 |
| Germany | Berlin | Berlin | 52,555 |
| Austria | Vienna | Vienna | 51,844 |
| Spain | Madrid | Madrid | 44,981 |
| France | Ile-de-France | Paris | 42,245 |

### Q20. Calculate Total Sales and Order Quantity by Customer

```python
tata_data.groupby("CustomerName")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_OrderQty=("OrderQuantity", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:** 792 Customers

**Top 5 Customers:**

| Customer | Total Sales | Order Qty |
|---|---:|---:|
| Angie Massengill | 16,146 | 102 |
| Lola Hughes | 13,191 | 127 |
| Ashton Charles | 13,056 | 63 |
| Isaac David | 11,271 | 110 |
| Philip Newsom | 10,893 | 80 |

### Q21. Identify the Top 5 Products by Sales

Display product name, total sales, and total order quantity.

```python
tata_tb2.groupby("ProductName")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_OrderQty=("OrderQuantity", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .head(5)\
    .reset_index()
```

**Output:**

| Product | Total Sales | Order Qty |
|---|---:|---:|
| Nokia Smart Phone, Full Size | 30,645 | 54 |
| Hamilton Beach Stove, Silver | 16,890 | 33 |
| Cisco Smart Phone, Cordless | 14,723 | 29 |
| Novimex Executive Leather Armchair, Red | 13,898 | 44 |
| Cisco Smart Phone, with Caller ID | 13,215 | 25 |

### Q22. Find Cities Having Total Sales Greater Than 35,000

```python
tata_data.groupby("City")\
    .agg(
        Total_Sales=("Sales", "sum")
    )\
    .query("Total_Sales > 35000")\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:**

| City | Total Sales |
|---|---:|
| London | 69,230 |
| Berlin | 52,555 |
| Vienna | 51,844 |
| Madrid | 44,981 |
| Paris | 42,245 |

### Q23. Find Customers Having Total Sales Greater Than 10,000

```python
tata_data.groupby("CustomerName")\
    .agg(
        Total_Sales=("Sales", "sum")
    )\
    .query("Total_Sales > 10000")\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:** 8 Customers

| Customer | Total Sales |
|---|---:|
| Angie Massengill | 16,146 |
| Lola Hughes | 13,191 |
| Ashton Charles | 13,056 |
| Isaac David | 11,271 |
| Philip Newsom | 10,893 |
| Joel Peters | 10,477 |
| Bettie Lang | 10,466 |
| Audrey Knowles | 10,363 |

### Q24. Calculate Sales and Profit by Ship Mode

Sort sales in ascending order and profit in descending order.

```python
tata_data.groupby("ShipMode")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .sort_values(
        ["Total_Sales", "Total_Profit"],
        ascending=[True, False]
    )\
    .reset_index()
```

**Output:**

| Ship Mode | Total Sales | Total Profit |
|---|---:|---:|
| Immediate | 131,314 | 17,569 |
| Priority | 320,426 | 32,639 |
| Economy Plus | 483,965 | 54,336 |
| Economy | 1,412,777 | 178,696 |

### Q25. Calculate Total Sales for North and Central Regions

```python
tata_data.groupby("Region")\
    .agg(
        Total_Sales=("Sales", "sum")
    )\
    .query("Region in ['North', 'Central']")\
    .reset_index()
```

**Output:**

| Region | Total Sales |
|---|---:|
| Central | 1,315,253 |
| North | 515,979 |

### Q26. Calculate Total Sales and Profit for Italy and Spain

```python
tata_data.groupby("Country")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .query("Country in ['Italy', 'Spain']")\
    .reset_index()
```

**Output:**

| Country | Total Sales | Total Profit |
|---|---:|---:|
| Italy | 252,742 | 15,802 |
| Spain | 249,402 | 47,067 |

---

## Section 4: Advanced Business Analysis

### Q27. Calculate Year-Wise Total Sales and Profit

Sort sales from highest to lowest.

```python
tata_data["Year"] = pd.to_datetime(
    tata_data["OrderDate"]
).dt.year

tata_data.groupby("Year")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .sort_values("Total_Sales", ascending=False)\
    .reset_index()
```

**Output:**

| Year | Total Sales | Total Profit |
|---|---:|---:|
| 2014 | 755,030 | 85,330 |
| 2013 | 630,224 | 77,200 |
| 2012 | 548,880 | 66,223 |
| 2011 | 414,348 | 54,487 |

### Q28. Find the Top 10 Customers by Total Spending

Display customer name, total amount spent, and number of orders placed.

```python
tata_data.groupby("CustomerName")\
    .agg(
        Total_Amount_Spent=("Sales", "sum"),
        Total_Orders_Placed=("OrderID", "nunique")
    )\
    .sort_values("Total_Amount_Spent", ascending=False)\
    .head(10)\
    .reset_index()
```

**Top 10 Customers:**

| Customer | Amount Spent | Orders |
|---|---:|---:|
| Angie Massengill | 16,146 | 10 |
| Lola Hughes | 13,191 | 9 |
| Ashton Charles | 13,056 | 10 |
| Isaac David | 11,271 | 10 |
| Philip Newsom | 10,893 | 10 |
| Joel Peters | 10,477 | 6 |
| Bettie Lang | 10,466 | 6 |
| Audrey Knowles | 10,363 | 9 |
| Lilly Le Grand | 9,962 | 11 |
| Elijah Sodeman | 9,689 | 10 |

### Q29. Identify the Top 3 Preferred Products for Each Customer

Identify customer preferences based on total product sales.

```python
customer_products = tata_data.groupby(
    ["CustomerName", "ProductName"]
).agg(
    Total_Sales=("Sales", "sum")
).reset_index()

customer_products = customer_products.sort_values(
    ["CustomerName", "Total_Sales"],
    ascending=[True, False]
)

top_3_products = customer_products.groupby(
    "CustomerName"
).head(3).reset_index(drop=True)

top_3_products
```

**Output:** 2,322 rows × 3 columns

**Sample Results:**

| Customer | Product | Total Sales |
|---|---|---:|
| Aaron Bootman | Brother Fax and Copier, Color | 1,543 |
| Aaron Bootman | HP Personal Copier, Digital | 632 |
| Aaron Bootman | Belkin Keyboard, Ergonomic | 245 |
| Aaron Cunningham | Eldon File Cart, Single Width | 809 |
| Aaron Cunningham | Hon Rocking Chair, Red | 392 |

### Q30. Find the 7th Rank Customer Based on Total Sales

```python
customer_sales = tata_data.groupby("CustomerName")\
    .agg(
        Total_Sales=("Sales", "sum")
    )\
    .reset_index()

customer_sales["Rank"] = customer_sales[
    "Total_Sales"
].rank(
    method="dense",
    ascending=False
).astype(int)

customer_sales.query("Rank == 7")[
    ["CustomerName", "Total_Sales", "Rank"]
]
```

**Output:**

| Customer | Total Sales | Rank |
|---|---:|---:|
| Bettie Lang | 10,466 | 7 |

### Q31. Calculate Total Sales and Profit for 2011 and 2013

```python
tata_data["Year"] = pd.to_datetime(
    tata_data["OrderDate"]
).dt.year

tata_data.groupby("Year")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .query("Year in [2011, 2013]")\
    .reset_index()
```

**Output:**

| Year | Total Sales | Total Profit |
|---|---:|---:|
| 2011 | 414,348 | 54,487 |
| 2013 | 630,224 | 77,200 |

### Q32. Calculate Sales, Profit and Order Quantity by Country, State, Category and Subcategory

Sort results by sales from highest to lowest.

```python
tata_data.groupby(
    ["Country", "State", "Category", "SubCategory"]
)\
.agg(
    Total_Sales=("Sales", "sum"),
    Total_Profit=("Profit", "sum"),
    Total_OrderQty=("OrderQuantity", "sum")
)\
.sort_values("Total_Sales", ascending=False)\
.reset_index()
```

**Output:** 1,364 rows × 7 columns

**Top Results:**

| Country | State | Category | Subcategory | Sales |
|---|---|---|---|---:|
| United Kingdom | England | Furniture | Bookcases | 52,576 |
| United Kingdom | England | Technology | Phones | 52,262 |
| United Kingdom | England | Technology | Copiers | 49,025 |
| United Kingdom | England | Office Supplies | Storage | 42,752 |
| United Kingdom | England | Technology | Machines | 33,920 |

---

## Section 5: Dynamic Python Functions

### Q33. Create a Dynamic Function to Calculate Sales by Region

```python
def region_sales(region):

    df = tata_data

    return (
        df[df["Region"] == region]
        .groupby("Region")[["Sales"]]
        .sum()
        .reset_index()
    )

# Function Call
region_sales("North")
```

**Output:**

| Region | Sales |
|---|---:|
| North | 515,979 |

### Q34. Create a Dynamic Function to Calculate Sales and Profit by Country

```python
def get_country_sales_profit(country):

    return (
        tata_data[tata_data["Country"] == country]
        .groupby("Country")[["Sales", "Profit"]]
        .sum()
        .reset_index()
    )

# Function Call
get_country_sales_profit("United Kingdom")
```

**Output:**

| Country | Sales | Profit |
|---|---:|---:|
| United Kingdom | 420,497 | 90,382 |

### Q35. Create a Dynamic Function to Calculate Order Quantity by Category

```python
def get_category_orderqty(category):

    return (
        tata_tb2[tata_tb2["Category"] == category]
        .groupby("Category")[["OrderQuantity"]]
        .sum()
        .reset_index()
    )

# Function Call
get_category_orderqty("Office Supplies")
```

**Output:**

| Category | Order Quantity |
|---|---:|
| Office Supplies | 19,902 |

### Q36. Create a Dynamic Function to Calculate Sales and Profit by City

```python
def get_city_sales_profit(city):

    return (
        tata_data[tata_data["City"] == city]
        .groupby("City")[["Sales", "Profit"]]
        .sum()
        .reset_index()
    )

# Function Call
get_city_sales_profit("Stockholm")
```

**Output:**

| City | Sales | Profit |
|---|---:|---:|
| Stockholm | 17,498 | -11,633 |

---

# 📈 Key Business Insights

Based on the analysis performed in this assignment, the following insights were identified:

| Business Metric | Result |
|---|---:|
| Total Records in Dataset 1 | 4,117 |
| Total Records in Dataset 2 | 8,047 |
| Unique Customers | 792 |
| Unique Products | 1,810 |
| Unique Countries | 15 |
| Unique States | 127 |
| Unique Cities | 999 |
| Total Regions | 3 |
| Total Sales | 2,348,482 |
| Total Profit | 283,240 |
| Total Order Quantity | 30,354 |

## 💡 Important Analytical Findings

1. **Best Performing Category:** Technology generated the highest sales of 886,015.

2. **Most Profitable Category:** Office Supplies generated the highest profit of 124,952.

3. **Top Performing Product:** Nokia Smart Phone, Full Size recorded the highest sales among the products, with 30,645.

4. **Top Performing Region:** Central recorded sales of 1,315,253.

5. **Top Performing City:** London generated the highest city-level sales of 69,230.

6. **Highest Sales Year:** 2014 recorded the highest annual sales of 755,030.

7. **Top Customer:** Angie Massengill generated the highest customer sales of 16,146.

8. **Dynamic Reporting:** Python functions were developed to calculate sales, profit, and order quantities based on user-provided regions, countries, categories, and cities.

## 📚 Python Concepts & Functions Practiced

| Concept | Functions / Methods |
|---|---|
| Data Loading | `pd.read_csv()` |
| Data Exploration | `shape`, `head()`, `nunique()` |
| Date Analysis | `pd.to_datetime()`, `dt.year` |
| Data Merging | `pd.merge()` |
| Data Aggregation | `groupby()`, `agg()`, `sum()` |
| Data Filtering | `query()`, Boolean Indexing |
| Data Sorting | `sort_values()` |
| Index Management | `reset_index()` |
| Ranking | `rank()` |
| Top Records | `head()` |
| Dynamic Functions | `def`, `return` |

## 🚀 Project Learnings

Through this project, I gained practical experience in:

- Working with multiple datasets using Pandas.
- Merging datasets using common keys.
- Performing complex group-by operations.
- Analyzing sales and profitability across different business dimensions.
- Identifying top-performing products and customers.
- Applying ranking techniques to business data.
- Developing dynamic and reusable Python functions.
- Translating business questions into analytical queries.
- Extracting meaningful insights from transaction-level data.

## 🏁 Conclusion

The TATA NEU Sales Data Analysis project demonstrates the practical application of Python and Pandas in solving real-world business analysis problems.

By completing all 36 questions, I developed hands-on experience in data exploration, data merging, aggregation, filtering, sorting, customer analysis, product analysis, ranking, and dynamic reporting.

This project strengthened my Python programming and analytical skills and provided a foundation for more advanced Data Analytics and Business Intelligence projects.

---

## 👨‍💻 Author

**Pratik Bhatt**

Aspiring Data Analyst | Python | SQL | Pandas | Data Analytics

📌 GitHub: [Add Your GitHub Profile Link Here]

---

⭐ **If you find this project useful, please consider giving this repository a Star!**

*Thank you for visiting my project.*
