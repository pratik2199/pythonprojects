
# 🛒 Electronic Store Data Analysis using Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)
![Data Analysis](https://img.shields.io/badge/Project-Data%20Analysis-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project focuses on analyzing an **Electronic Store (Ele_Store) dataset** using Python and the Pandas library.

The objective is to explore the dataset, perform data analysis, calculate business metrics, and generate meaningful insights related to sales, profit, orders, products, countries, regions, and promotional campaigns.

The project contains **30 Python-based analytical questions and solutions**, covering essential data manipulation and aggregation techniques.

## 🎯 Project Objectives

- Explore and understand the dataset.
- Identify unique products, countries, regions, and sales channels.
- Calculate total orders, sales, and profits.
- Analyze sales performance across countries and regions.
- Evaluate product and manufacturer performance.
- Understand promotional campaign performance.
- Apply filtering, grouping, sorting, and aggregation using Pandas.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation and Analysis |
| Jupyter Notebook | Code Execution |
| DataFrame | Structured Data Analysis |

## 📂 Dataset Information

**Dataset Name:** Ele_Store

The dataset contains the following 20 columns:

- OrderID
- OrderDate
- UnitCost
- Price
- OrderQty
- CostofSales
- Sales
- Profit
- Channel
- PromotionName
- ProductName
- Manufacturer
- ProductSubCategory
- ProductCategory
- Region
- City
- Country

---

# 📊 Python Assignment – Questions & Solutions

## 1. Display the List of Columns

```python
list(ele_store.columns)
```

## 2. Display the Top 5 Rows

```python
ele_store.head(5)
```

## 3. Display the Bottom 5 Rows

```python
ele_store.tail(5)
```

## 4. Calculate the Total Number of Orders

```python
ttlorder = ele_store["OrderID"].count()
print("Total number of orders placed:", ttlorder)
```

**Result:** 15,000 Orders

## 5. Find Unique Sales Channels and Their Count

```python
unique_channel = list(ele_store["Channel"].unique())
print("Unique channels:", unique_channel)

count_channel = ele_store["Channel"].nunique()
print("Count of unique channels:", count_channel)
```

**Result:** 4 Unique Channels

- Store
- Online
- Reseller
- Catalog

## 6. Calculate the Total Number of Cities

```python
count_city = ele_store["City"].nunique()
print("Total number of cities:", count_city)
```

**Result:** 263 Cities

## 7. Find Unique Countries and Their Count

```python
unique_country = list(ele_store["Country"].unique())
print("Unique countries:", unique_country)

count_country = ele_store["Country"].nunique()
print("Count of countries:", count_country)
```

**Result:** 34 Countries

## 8. Find Unique Regions and Their Count

```python
unique_regions = list(ele_store["Region"].unique())
print("Unique regions:", unique_regions)

count_regions = ele_store["Region"].nunique()
print("Count of regions:", count_regions)
```

**Result:** 3 Regions

- Europe
- North America
- Asia

## 9. Calculate Total Cities by Country in Descending Order

```python
ele_store.groupby("Country")[["City"]].count()\
    .sort_values("City", ascending=False)\
    .reset_index()
```

## 10. Calculate the Total Number of Products

```python
product_list = ele_store["ProductName"].count()
print("Total number of products:", product_list)
```

**Result:** 15,000 Records

## 11. Calculate Total Sales and Total Profit

```python
ttl_sale = ele_store["Sales"].sum().round(2)
print("Total sales:", ttl_sale)

ttl_profit = ele_store["Profit"].sum().round(2)
print("Total profit:", ttl_profit)
```

**Results:**

- Total Sales: 55,391,759.79
- Total Profit: 31,587,437.29

## 12. Calculate Total Sales by Region and Country

```python
ele_store.groupby(["Country", "Region"])[["Sales"]]\
    .sum()\
    .sort_values("Sales", ascending=False)\
    .round(2)\
    .reset_index()
```

## 13. Calculate Total Order Quantity by Promotion Name

```python
ele_store.groupby(["PromotionName"])[["OrderQty"]].sum()\
    .sort_values("OrderQty", ascending=False)\
    .reset_index()
```

## 14. Find the Top 7 Countries by Sales

```python
ele_store.groupby(["Country"])[["Sales"]].sum()\
    .sort_values("Sales", ascending=False)\
    .round(2)\
    .reset_index()\
    .head(7)
```

## 15. Calculate Total Sales in the Asia Region

```python
ttl_region_sales = ele_store.query("Region == 'Asia'")["Sales"]\
    .sum()\
    .round(2)

print("Total sales in Asia region:", ttl_region_sales)
```

**Result:** 12,412,345.06

## 16. Calculate Total Sales in Asia Region and India

```python
ttl_sale = ele_store.query(
    "Region == 'Asia' and Country == 'India'"
)["Sales"].sum().round(2)

print("Total sales in Asia region and India:", ttl_sale)
```

**Result:** 598,404.61

## 17. Calculate Total Profit in Europe Region and Denmark

```python
ttl_profit = ele_store.query(
    "Region == 'Europe' and Country == 'Denmark'"
)["Profit"].sum().round(2)

print("Total profit in Europe region and Denmark:", ttl_profit)
```

**Result:** 45,194.07

## 18. Calculate Total Order Quantity by Manufacturer and Product Name

```python
ele_store.groupby(["Manufacturer", "ProductName"])[["OrderQty"]]\
    .sum()\
    .reset_index()
```

**Result:** 1,638 rows × 3 columns

## 19. Analyze Products by Total Order Quantity and Sales

```python
ele_store.groupby("ProductName")[["OrderQty", "Sales"]]\
    .sum()\
    .sort_values("OrderQty", ascending=False)\
    .reset_index()\
    .rename(columns={
        "OrderQty": "Ttl_OrderQty",
        "Sales": "Ttl_sales"
    })
```

## 20. Find Cities Having Total Order Quantity Greater Than 10,000

```python
ele_store.groupby("City")[["OrderQty"]]\
    .sum()\
    .query("OrderQty > 10000")\
    .reset_index()
```

**Results:**

| City | Order Quantity |
|---|---:|
| Beijing | 30,547 |
| Berlin | 13,841 |
| Bethesda | 20,498 |
| North Harford | 24,806 |
| Seattle | 12,174 |

## 21. Find Products Having Total Sales Less Than 1,000

```python
ele_store.groupby("ProductName")[["Sales"]]\
    .sum()\
    .rename(columns={"Sales": "Total_Sales"})\
    .query("Total_Sales < 1000")\
    .sort_values("Total_Sales", ascending=True)\
    .round(2)\
    .reset_index()\
    .head(10)
```

## 22. Find Products Having Total Profit Greater Than 200,000

```python
ele_store.groupby("ProductName")[["Profit"]]\
    .sum()\
    .query("Profit > 200000")\
    .sort_values("Profit", ascending=False)\
    .rename(columns={"Profit": "Total_Profit"})\
    .round(2)\
    .reset_index()
```

**Result:** 6 Products

## 23. Calculate Total Sales in China and Beijing

```python
ele_store.query(
    "Country == 'China' and City == 'Beijing'"
)\
.agg(Total_Sales=("Sales", "sum"))\
.round(2)
```

**Result:** 6,596,953.10

## 24. Calculate Total Sales for Asian Holiday Promotion

```python
ele_store.query(
    "PromotionName == 'Asian Holiday Promotion'"
)\
.agg(Total_Sales=("Sales", "sum"))\
.round(2)
```

**Result:** 3,615,193.99

## 25. Calculate Total Profit by Contoso, Ltd Manufacturer

```python
ele_store.query(
    "Manufacturer == 'Contoso, Ltd'"
)\
.agg(Total_Profit=("Profit", "sum"))\
.round(2)
```

**Result:** 5,670,159.66

## 26. Calculate Total Sales and Order Quantity by Product Category

```python
ele_store.groupby("ProductCategory")\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_OrderQty=("OrderQty", "sum")
    )\
    .round(2)\
    .sort_values("Total_OrderQty", ascending=False)\
    .reset_index()
```

## 27. Calculate Total Sales Between 1,057 and 26,700 by Region

```python
ele_store.query("Sales > 1057 and Sales <= 26700")\
    .groupby("Region")\
    .agg(Total_Sales=("Sales", "sum"))\
    .round(2)\
    .reset_index()
```

**Results:**

| Region | Total Sales |
|---|---:|
| Asia | 10,767,755.59 |
| Europe | 9,331,408.23 |
| North America | 29,290,519.84 |

## 28. Calculate the Number of Orders Placed in Pittsfield

```python
ele_store.query("City == 'Pittsfield'")[["OrderID"]]\
    .count()
```

**Result:** 31 Orders

## 29. Calculate Total Sales and Profit by Region, Country, and City

```python
ele_store.groupby(["Region", "City", "Country"])\
    .agg(
        Total_Sales=("Sales", "sum"),
        Total_Profit=("Profit", "sum")
    )\
    .round(2)\
    .reset_index()
```

**Result:** 263 rows × 5 columns

## 30. Calculate Total Unit Cost and Total Price by Product Category, Subcategory, and Manufacturer

```python
ele_store.groupby([
    "ProductCategory",
    "ProductSubCategory",
    "Manufacturer"
])\
    .agg(
        Total_Unitcost=("UnitCost", "sum"),
        Total_Price=("Price", "sum")
    )\
    .reset_index()\
    .round(2)
```

---

# 📈 Key Project Highlights

Based on the analysis performed in this assignment:

| Business Metric | Result |
|---|---:|
| Total Orders / Records | 15,000 |
| Total Products / Records | 15,000 |
| Unique Countries | 34 |
| Unique Cities | 263 |
| Unique Regions | 3 |
| Unique Sales Channels | 4 |
| Total Sales | 55,391,759.79 |
| Total Profit | 31,587,437.29 |
| Total Order Quantity in Asia | 12,412,345.06 |

## 💡 Key Learnings

Through this project, I practiced and strengthened my knowledge of:

- Data exploration using Pandas.
- Selecting and filtering DataFrame columns.
- Using `head()`, `tail()`, `unique()`, and `nunique()`.
- Applying `groupby()` and `agg()` functions.
- Performing conditional filtering using `query()`.
- Calculating sums and counts.
- Sorting datasets using `sort_values()`.
- Renaming columns and resetting indexes.
- Extracting business insights from structured data.

## 🚀 Conclusion

This Electronic Store Data Analysis project demonstrates the practical application of Python and Pandas for business data analysis.

By answering 30 analytical questions, I explored sales performance, profitability, geographical distribution, product performance, and promotional campaigns.

This assignment helped me gain practical experience in data manipulation, data aggregation, and extracting meaningful insights from real-world business datasets.

---

## 👨‍💻 Author

**Pratik Bhatt**

*Python | Data Analytics | Pandas | Business Intelligence*

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

