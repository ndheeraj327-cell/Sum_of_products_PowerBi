# 📊 E-Commerce Customer & Product Analysis — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-EDA-blue?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-Interactive-green?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Project-black?style=for-the-badge\&logo=github)

## 📌 Project Overview

This project is an **interactive Power BI dashboard** designed to analyze **e-commerce customer and product data**.

The dashboard combines customer and product information to explore patterns across:

* 🌎 Customer locations
* 🏙️ Customer cities
* 🗺️ Customer states
* 👤 Customer IDs
* 📦 Product categories
* 📏 Product dimensions
* 📝 Product description length
* 📸 Number of product photos
* 🏷️ Product name length

The main objective of this project is to transform raw e-commerce data into **meaningful visual insights** that can help understand customer distribution and product characteristics.

---

## 🎯 Project Objectives

The primary objectives of this Power BI project are:

1. Analyze the geographical distribution of customers.
2. Compare customer activity across different cities and states.
3. Analyze product characteristics across product categories.
4. Examine product dimensions such as height, width, and length.
5. Analyze product description and name lengths.
6. Understand the distribution of product photographs.
7. Build an interactive dashboard for easy exploration of the data.
8. Present complex data through simple and understandable visualizations.

---

## 🛠️ Tools & Technologies

| Tool                       | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| **Power BI Desktop**       | Dashboard development and visualization   |
| **Power Query**            | Data cleaning and transformation          |
| **DAX**                    | Measures and calculations                 |
| **Data Modeling**          | Connecting customer and product data      |
| **Bing Maps / Map Visual** | Geographical analysis                     |
| **GitHub**                 | Project documentation and version control |

---

## 🗂️ Dataset

The project works with two primary data tables:

### 👥 Customers Table

The customer table contains information related to customer locations and identification.

Important fields include:

* `customer_id`
* `customer_city`
* `customer_state`

### 📦 Products Table

The products table contains information about different products and their physical/content characteristics.

Important fields include:

* `product_category`
* `product_length_cm`
* `product_height_cm`
* `product_width_cm`
* `product_description_length`
* `product_name_length`
* `product_photos_qty`

---

## 🔄 Data Analysis Workflow

The project follows a typical data analytics workflow:

```text
Raw Data
   ↓
Data Import
   ↓
Data Cleaning & Transformation
   ↓
Data Modeling
   ↓
DAX Calculations
   ↓
Data Visualization
   ↓
Interactive Power BI Dashboard
   ↓
Business Insights
```

---

## 📊 Dashboard Visualizations

### 1. Customer Geographic Analysis

The dashboard uses a **map visualization** to represent customer distribution geographically.

The map allows analysis based on:

* Customer city
* Customer state
* Customer location

This helps identify geographical patterns in the customer base.

---

### 2. Customer Distribution by City & State

A **donut chart** is used to analyze customer-related product metrics across selected customer locations.

The visualization includes locations such as:

* Brasília — DF
* Cachoeiro de Itapemirim — ES
* Fortaleza — CE
* Manaus — AM
* Nova Venécia — ES
* Parambu — CE
* Serra — ES
* Vitória — ES

This provides a quick comparison of the contribution of different customer locations.

---

### 3. Product Category Analysis

The dashboard analyzes product characteristics according to **product category**.

Metrics include:

* Product description length
* Product height
* Product length
* Product name length
* Product photos quantity
* Product width

This helps identify differences in product characteristics across categories.

---

### 4. Product Dimension Analysis

The dashboard examines physical product dimensions using:

* `product_length_cm`
* `product_height_cm`
* `product_width_cm`

These metrics can be used to understand product size patterns and support logistics-related analysis.

---

### 5. Product Content Analysis

The project also analyzes:

* Product description length
* Product name length
* Number of product photos

These metrics can provide useful information about how products are presented on an e-commerce platform.

---

## 📈 Key Metrics Analyzed

| Metric                     | Description                                        |
| -------------------------- | -------------------------------------------------- |
| Product Length             | Length of the product in centimeters               |
| Product Height             | Height of the product in centimeters               |
| Product Width              | Width of the product in centimeters                |
| Product Description Length | Number of characters/units in product descriptions |
| Product Name Length        | Length of product names                            |
| Product Photos Quantity    | Number of photographs associated with a product    |
| Customer City              | Geographic location of customers                   |
| Customer State             | State/region of customers                          |

---

## 💡 Key Insights

The dashboard can be used to identify several useful patterns:

### 🌎 Geographic Insights

Customer data can reveal which cities and states have a larger representation in the dataset.

This can help businesses understand their geographical customer distribution.

### 📦 Product Insights

Product dimensions can help identify differences between product categories and potentially support:

* Packaging decisions
* Warehouse planning
* Transportation planning
* Logistics analysis

### 📸 Product Presentation

The number of product photos, product name length, and description length can be analyzed to understand how products are presented to customers.

### 🏷️ Category-Level Comparison

Comparing product characteristics by category makes it easier to identify categories with:

* Larger products
* Longer descriptions
* More product images
* Different naming patterns

---

## 🎨 Dashboard Features

The Power BI report provides:

* ✅ Interactive visualizations
* ✅ Geographic analysis
* ✅ Customer-level analysis
* ✅ Product-level analysis
* ✅ Product category comparison
* ✅ Interactive filters
* ✅ Drill-through functionality
* ✅ Tooltips
* ✅ Multiple visual types
* ✅ Data-driven insights

---

## 🧮 Power BI / DAX Concepts Used

The project can demonstrate practical knowledge of:

* Measures
* Aggregations
* `SUM()`
* `COUNT()`
* `DISTINCTCOUNT()`
* Calculated columns
* Data relationships
* Filters
* Slicers
* Drill-through
* Tooltips
* Visual-level filtering
* Page-level filtering

Example measure:

```DAX
Total Product Length =
SUM(products[product_length_cm])
```

Example:

```DAX
Total Product Photos =
SUM(products[product_photos_qty])
```

Example:

```DAX
Total Customers =
DISTINCTCOUNT(customers[customer_id])
```

---

## 🖥️ Dashboard Preview

### Power BI Dashboard

![Power BI Dashboard](Screenshot%202026-08-19%20191218.png)

> **Tip:** Keep the screenshot in the root directory of your GitHub repository, or place it inside an `images` folder and update the image path accordingly.

For example:

```text
Ecommerce-PowerBI-Analysis/
│
├── README.md
├── Ecommerce_Analysis.pbix
│
├── data/
│   ├── customers.csv
│   └── products.csv
│
├── images/
│   └── dashboard.png
│
└── documentation/
```

If the screenshot is stored inside `images`, use:

```markdown
![Power BI Dashboard](images/dashboard.png)
```

---

## 📁 Recommended Repository Structure

```text
E-Commerce-PowerBI-Analysis/
│
├── README.md
│
├── Ecommerce_Analysis.pbix
│
├── data/
│   ├── customers.csv
│   └── products.csv
│
├── images/
│   └── dashboard.png
│
└── documentation/
    └── project_notes.md
```

---

## 🚀 How to Use This Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/E-Commerce-PowerBI-Analysis.git
```

### 2. Open the Power BI File

Open:

```text
Ecommerce_Analysis.pbix
```

using **Power BI Desktop**.

### 3. Load the Dataset

If required, update the dataset/file paths in Power Query.

### 4. Explore the Dashboard

Use the available visualizations, filters, and drill-through options to explore customer and product patterns.

---

## 🔍 Skills Demonstrated

This project demonstrates practical skills in:

* 📊 Power BI
* 🧹 Data Cleaning
* 🔄 Power Query
* 🧮 DAX
* 🗃️ Data Modeling
* 📈 Data Visualization
* 🌎 Geographical Analysis
* 👥 Customer Analysis
* 📦 Product Analysis
* 📑 Business Intelligence
* 📝 Data Storytelling

---

## 🎓 Project Use Case

This project is suitable for demonstrating **Power BI and Data Analyst skills** during:

* Data Analyst interviews
* Business Analyst interviews
* Power BI interviews
* College projects
* Portfolio presentations
* GitHub portfolio development

---

## 💼 Interview Explanation

You can explain the project in an interview like this:

> **"I developed an interactive Power BI dashboard to analyze e-commerce customer and product data. I worked with customer and product tables and analyzed customer distribution by city and state along with different product characteristics such as length, height, width, description length, name length, and number of product photos. I used Power Query for data transformation, data modeling for connecting the datasets, and DAX for creating analytical measures. Finally, I created interactive visualizations including donut charts, bar charts, and map-based analysis to convert the raw data into meaningful insights."**

---

## 🚀 Future Improvements

The project can be enhanced by adding:

* 📌 Sales and revenue analysis
* 📌 Order and payment analysis
* 📌 Customer segmentation
* 📌 Customer retention analysis
* 📌 Product performance analysis
* 📌 KPI cards
* 📌 Monthly/Yearly trends
* 📌 Profitability analysis
* 📌 Advanced DAX measures
* 📌 Drill-through customer profiles
* 📌 Dynamic tooltips
* 📌 Forecasting
* 📌 AI-powered insights

---

## 📌 Project Status

**Status:** ✅ Completed

**Project Type:** Data Analytics / Business Intelligence

**Tool:** Microsoft Power BI

**Focus:** Customer & Product Analysis

---

## 👨‍💻 Author

**Dheeraj Singh Negi**

B.Tech — Computer Science Engineering

### Skills

`Power BI` `Excel` `SQL` `Python` `Pandas` `NumPy` `Data Analysis` `Data Visualization`

---

## ⭐ If You Like This Project

If you find this project useful, consider giving the repository a ⭐ **Star** on GitHub.

Feel free to explore the project, suggest improvements, or connect with me for collaboration.

---

### 📜 License

This project is created for **educational, portfolio, and data analytics demonstration purposes**.
