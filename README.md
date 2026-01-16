# Online Retail Customer & Revenue Analysis

## 📌 Project Overview
This project analyzes online retail transaction data to understand customer behavior, revenue trends, return losses, and customer segmentation using RFM analysis.  
The goal is to derive business insights and present them through an interactive Power BI dashboard.

---

## 📂 Dataset
- Source: Online Retail Dataset
- Data includes:
  - Customer transactions
  - Invoice dates
  - Quantity and unit price
  - Country information

---

## 🧹 Data Cleaning & Preparation
The following steps were performed using Python:
- Removed duplicate records
- Handled missing customer IDs
- Removed invalid unit prices
- Created revenue column (`quantity × unit price`)
- Identified returned transactions (negative quantities)
- Converted invoice dates to proper datetime format

---

## 📊 Exploratory Data Analysis (EDA)
Key analyses performed:
- Monthly revenue trend analysis (2011)
- Country-wise revenue contribution
- Return loss analysis
- Top customers by total revenue
- Customer lifetime calculation

---

## 🧠 RFM Customer Segmentation
Customers were segmented using **RFM Analysis**:
- **Recency**: Days since last purchase
- **Frequency**: Number of purchases
- **Monetary**: Total revenue generated

Customers were categorized into:
- VIPs
- Loyal Customers
- Needs Attention
- At Risk

---

## 📈 Power BI Dashboard
The Power BI dashboard includes:

### Page 1: Revenue Overview
- Net Revenue
- Total Customers
- Total Orders
- Return Loss
- Monthly Revenue Trend
- Country-wise Revenue Distribution

### Page 2: Customer Segmentation
- Customer distribution by RFM segment
- Revenue contribution by customer segment
- Average revenue per customer by segment
- Interactive slicers (Country, Customer Segment)

---

## 💡 Key Insights
- VIP customers contribute the majority of total revenue despite being fewer in number.
- United Kingdom is the dominant revenue-generating country.
- Returned orders result in significant revenue loss.
- The final month shows a revenue drop due to partial data availability.

---

## 🧾 Business Recommendations
- Focus retention strategies on VIP and Loyal customers.
- Create re-engagement campaigns for At Risk customers.
- Reduce return rates by analyzing return-heavy products.
- Expand high-performing product lines in top revenue countries.

---

## 🛠 Tools & Technologies
- Python (Pandas, Matplotlib, Seaborn)
- Power BI
- VS Code
- GitHub

---

## 📁 Project Files
- `Data cleaning.ipynb` – Data preprocessing and analysis
- `cleaned_data.csv` – Cleaned dataset
- `daily_revenue.csv` – Daily revenue summary
- `rfm_segments.csv` – RFM segmentation results
- `Online_Retail_RFM_Dashboard.pbix` – Power BI dashboard

---

## 📌 Author
Dhanu Sh
