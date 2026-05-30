# 📊 Maincrafts Data Analytics Project: Task 1

An executive data analytics end-to-end framework built to clean transactional sales records, perform relational diagnostic modeling using advanced SQL scripting, and map data visually onto an interactive Power BI Executive Dashboard.

---

## 📂 Project Repository Structure

*   📁 **`cleaned_sales_data.xlsx`**: The primary audited and transformed transactional dataset.
*   📁 **`Task1_Final_Report.pdf`**: Comprehensive project deliverable report containing structural database code templates, verified processing outputs, and deep business analytical summaries.
*   📁 **`Task1_Dashboard_Export.pdf`**: High-fidelity, print-ready layout of the final production interactive business dashboard.

---

## 🛠️ Step 1: SQL Data Extraction Queries

The data warehouse schema was evaluated using four specialized analytics queries written to isolate high-performing market territories, product categories, and temporal revenue trends:

### 📝 Query 1: Total Sales Revenue by Market Region
```sql
SELECT region, SUM(sales) AS total_sales
FROM task1.sales
GROUP BY region
ORDER BY total_sales DESC;
```

### 📝 Query 2: Total Net Profit Margin by Product Category
```sql
SELECT category, SUM(profit) AS total_profit
FROM task1.sales
GROUP BY category
ORDER BY total_profit DESC;
```

### 📝 Query 3: Time-Series Continuous Monthly Revenue Trend
```sql
SELECT MONTH(order_date) AS month, SUM(sales) AS total_sales
FROM task1.sales
GROUP BY month
ORDER BY total_sales DESC;
```

### 📝 Query 4: Impact Analysis of Markdown Rates on Profitability
```sql
SELECT discount, AVG(profit) AS average_profit
FROM task1.sales
GROUP BY discount
ORDER BY discount ASC;
```

---

## 📈 Step 2: Executive Power BI Visual Dashboard

The dashboard interface turns complex transactional records into clean visual assets to support executive decision-making.

### High-Level KPI Summary Tiles
*   **Total Gross Sales Volume**: `4.59M`
*   **Total Consolidated Net Profit**: `572.79K`
*   **Total Order Transaction Count**: `10K`

### Visual Architecture
1.  **Territory Performance Horizontal Grid**: Evaluates gross volume metrics across geographic regions to track market capture.
2.  **Product Category Segment Distribution Slice Chart**: Tracks real-time cash flow margins to isolate major revenue streams.
3.  **Continuous Month-Wise Timeline Chart**: Tracks seasonal market trends to optimize logistics schedules.
4.  **Interactive Segment Slicers**: Provides instant, dynamic sorting by Region and Category across all page visualizations.

---

## 💡 Step 3: Mandatory Business Insights Report Summary

### 📋 Executive Diagnostic Findings
*   **Dominant Market Driver**: The **West** region leads all geographic zones, securing the highest overall gross sales volume.
*   **Highest Revenue Generator**: The **Technology** product segment serves as the most profitable business division, delivering superior net margins per order.
*   **Discount Margin Bleeding**: Aggressive promotions exceeding **15%** cause severe profit decline, generating direct financial losses on core standard inventory.
*   **Peak Traffic Window**: **November** yields peak time-series volume due to high-traffic seasonal holiday spending trends.

### 🚀 Strategic Corporate Recommendations
1.  **Implement Hard Discount Limits**: Enforce a strict **15% maximum cap** on general inventory clearance promotions to stop profit bleeding.
2.  **Reallocate Territory Expansion Capital**: Shift 10% of underperforming regional marketing budgets directly to the **West region** to capitalize on high-conversion channels.
3.  **Scale Logistics Scheduling**: Boost warehouse distribution stock for high-margin **Technology items** by 25% early in the third quarter to handle the seasonal November shopping rush.
