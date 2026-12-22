# 📊 Sales Performance & Business Intelligence Dashboard

### Interactive Business Intelligence Dashboard Using Tableau

![Complete Dashboard](03_Dashboard_Screenshots/Complete%20dashboard.png)

## 📌 Project Overview

The **Sales Performance & Business Intelligence Dashboard** is an interactive data visualization project developed using Tableau Desktop as part of the **Codomax Digital Internship – Week 4 (Advanced Level)**.

The project focuses on analyzing retail sales data and transforming raw business information into meaningful insights through interactive dashboards and visual analytics.

The dashboard provides an overview of sales performance, profitability, customer segments, product categories, and geographical distribution.

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Identify top-performing product categories and sub-categories.
- Understand customer purchasing patterns.
- Compare sales performance across geographical regions.
- Identify the top 10 customers by sales.
- Visualize state-wise sales distribution.
- Develop an interactive Business Intelligence dashboard.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Tableau Desktop | Data visualization and dashboard development |
| Microsoft Excel | Dataset inspection and management |
| CSV | Dataset format |
| GitHub | Project documentation and version control |

## 📂 Dataset Information

**Dataset:** Sample Superstore

The dataset contains retail transaction information, including:

- Order ID
- Order Date
- Ship Date
- Customer Name
- Customer Segment
- Product Category
- Product Sub-Category
- Sales
- Profit
- Quantity
- Discount
- State
- City
- Region

## 📈 Dashboard Visualizations

The project includes seven major visualizations:

| No. | Visualization | Description |
|---|---|---|
| 1 | Monthly Sales Trend | Analyzes monthly sales performance over time |
| 2 | Category Sales | Compares sales across product categories |
| 3 | Profit by Sub-Category | Examines product-level profitability |
| 4 | Sales by Region | Compares geographical sales performance |
| 5 | Customer Segment Analysis | Analyzes sales across customer segments |
| 6 | Top 10 Customers | Identifies the ten customers with the highest sales |
| 7 | Sales by State | Displays geographical sales distribution across the United States |

## 📊 Key Performance Indicators (KPIs)

The following calculated fields were created in Tableau:

### 1. Total Sales

```tableau
SUM([Sales])
```

### 2. Total Profit

```tableau
SUM([Profit])
```

### 3. Total Orders

```tableau
COUNTD([Order ID])
```

### 4. Average Order Value

```tableau
SUM([Sales]) / COUNTD([Order ID])
```

These calculated fields help measure important business performance indicators.

## 🎛️ Interactive Dashboard Features

The dashboard combines all seven visualizations into one interface.

Interactive features include:

- Category-based filtering
- Region-based filtering
- Order Date filtering
- Multiple visualizations in a unified dashboard
- Interactive exploration of sales and profitability data

## 🖼️ Project Screenshots

### 1. Complete Business Intelligence Dashboard

![Complete Dashboard](03_Dashboard_Screenshots/Complete%20dashboard.png)

### 2. Monthly Sales Trend

![Monthly Sales Trend](03_Dashboard_Screenshots/Monthly%20Sales%20Trend.png)

### 3. Category and Regional Analysis

![Category and Regional Analysis](03_Dashboard_Screenshots/Category%20and%20Regional%20Analysis.png)

### 4. Profit by Sub-Category

![Profit by Sub-Category](03_Dashboard_Screenshots/Profit%20by%20Sub-Category.png)

### 5. Customer Analysis

![Customer Analysis](03_Dashboard_Screenshots/Customer%20Analysis.png)

### 6. Interactive Filters

![Interactive Filters](03_Dashboard_Screenshots/Interactive%20filters%20working.png)

### 7. Geographical Analysis

![Geographical Analysis](03_Dashboard_Screenshots/Geographical%20Analysis.png)

## 📁 Project Structure

```text
Codomax_Week4_Business_Intelligence_Dashboard/
│
├── 01_Dataset/
│   └── Sample_Superstore.csv
│
├── 02_Tableau_Workbook/
│   └── Sales_Performance_Business_Intelligence_Dashboard.twbx
│
├── 03_Dashboard_Screenshots/
│   ├── Complete dashboard.png
│   ├── Monthly Sales Trend.png
│   ├── Category and Regional Analysis.png
│   ├── Profit by Sub-Category.png
│   ├── Customer Analysis.png
│   ├── Interactive filters working.png
│   └── Geographical Analysis.png
│
├── 04_Documentation/
│   └── Project_Documentation.pdf
│
└── README.md
```

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Connecting business datasets to Tableau Desktop.
- Creating calculated fields and business KPIs.
- Developing interactive data visualizations.
- Designing structured Business Intelligence dashboards.
- Analyzing customer, product, and regional performance.
- Understanding geographical data visualization.
- Presenting business data through visual storytelling.

## ⚙️ How to Explore the Project

1. Clone or download this repository.
2. Open the `02_Tableau_Workbook` folder.
3. Open the `.twbx` file using Tableau Desktop or a compatible Tableau application.
4. Explore the dashboard and available interactive filters.
5. Refer to the screenshots for a visual overview of the project.

## 🎓 Internship Information

| Details | Information |
|---|---|
| Organization | Codomax Digital |
| Program | Internship |
| Module | Week 4 – Business Intelligence Dashboard |
| Project Level | Advanced |
| Domain | Business Intelligence & Data Analytics |
| Visualization Tool | Tableau Desktop |

## 👨‍💻 Author

**Aditya Sawant**

B.Sc. Information Technology Student

Interested in Data Analytics, Business Intelligence, Python, SQL, and emerging technologies.

## 🔗 Project Links

**GitHub Repository:** Coming Soon

**Tableau Public Dashboard:** Not published

**LinkedIn Project Post:** Coming Soon

---

⭐ If you find this project interesting, feel free to explore the repository!

**Developed as part of the Codomax Digital Internship – Week 4 Business Intelligence Dashboard Project.**