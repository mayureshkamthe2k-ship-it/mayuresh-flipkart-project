# 📱 Flipkart Mobile Sales Analysis | Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green?style=for-the-badge)

> An interactive, Flipkart-branded Power BI dashboard that turns raw mobile phone listing data into clear answers on brand performance, pricing, specifications, customer ratings and discounts.

![Dashboard Preview](images/dashboard_page1.png)

## 📌 Project Overview
Online marketplaces list thousands of smartphones, and it is hard to tell which brands and configurations actually perform. This project analyzes Flipkart mobile phone data across **16 attributes** (brand, model, color, processor, RAM, ROM, display size, cameras, battery, rating, number of ratings, price, discount % and sales). It presents the results in a two-page interactive report.

Business questions it answers:
- Which brands generate the most sales and revenue share?
- How do RAM, processor and battery capacity vary across brands?
- Which colors and processors are most common or best rated?
- How do discounts, ratings and sales compare across brands?

## ✨ Features

### 📊 Interactive Visuals
| Visual | Purpose |
|---|---|
| Clustered column chart | Sales price by brand |
| Pie chart | Brand share of total sales price |
| Treemap | Battery capacity comparison by brand |
| Donut chart | Phone count by base color |
| Clustered bar chart | Ratings by processor |
| Clustered column chart | Sales price by individual model |
| KPI cards | Total discount and key model highlight |
| Detail table | Brand-wise ratings, discount and sales |

### 🎛️ Filtering & Interactivity
- **Slicers** for Brand, RAM and Sales Price that update every visual at once
- **Cross-filtering** between charts: click a brand to highlight it everywhere
- **Multi-page navigation** with a button linking the overview to the detail table

### 🧮 Data Modelling & DAX
- Custom measures: `Discount` and `Ratings`
- Data cleaned and typed in **Power Query** (headers promoted, text/integer/decimal types assigned)
- Single-table model of 16 fields, ready to extend with dimension tables

### 🎨 Design
- Flipkart-themed layout with custom background and logo
- Clean two-page structure: summary first, detail second

## 🛠️ Tech Stack
- **Power BI Desktop**: modelling and visualization
- **Power Query (M)**: data import and transformation
- **DAX**: calculated measures
- **CSV**: source data

## 📂 Repository Structure

├── flipkart_Sales_Analysis.pbit # Power BI template
├── FlipkartMobile.csv # Source dataset
├── images/ # Dashboard screenshots
└── README.md


## 🚀 How to Run
1. Clone or download this repository
2. Open `flipkart_Sales_Analysis.pbit` in **Power BI Desktop**
3. When prompted, select the path to `FlipkartMobile.csv`
4. Click **Load** and explore with the slicers

## 🔍 Key Insights
- 🏆 Top brand by sales: samsung,poco,realme,apple,xiaomi
- 💾 Most common RAM configuration: 1,2,3,4,6,8,12
- ⚙️ Highest-rated processor:Qualcomm,Mediatek
- 🎨 Most popular color: Blue,black,white,silver


## 📈 Skills Demonstrated
Data cleaning · Data modelling · DAX · Dashboard design · KPI selection · Data storytelling · E-commerce analytics

## 🔮 Future Improvements
- Add a SQL layer for data cleaning and querying
- Add average discount % and price-band segmentation
- Add a brand vs. rating scatter plot and a mobile-optimized layout

- ## Files
- `Supply_Chain_Project.pbix`: the Power BI report
- `supply_chain_data.csv`: the dataset
- `dashboard.png`:(https://github.com/mayureshkamthe2k-ship-it/mayuresh-flipkart-project/blob/main/Screenshot%202026-12-12%20202850.png).


## 👤 Author
**Mayuresh Kamthe**: Aspiring Data Analyst
🎓 Data Analytics Certification, Coding Cloud Institute (2026)
🔗 [LinkedIn](https://www.linkedin.com/in/mayuresh-kamthe-36bbb0266)
