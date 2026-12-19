# Portfolio

## ABOUT ME

I'm **Ayotomide Ezekiel Gbadamosi**, a Data Analyst with a First Class degree in Business Administration from Bowen University.

I use **Excel, Power BI, SQL, and Professional Dashboard Building** to analyze data, generate insights, and support business decisions. My experience includes financial operations, reconciliation, reporting, and ERP systems, with practical exposure to Sage X3 at Vitafoam Nigeria Plc.

I'm interested in **Data Analytics, Financial Analysis, Business Intelligence, and Business Process Improvement**.

---

## PROFESSIONAL ACHIEVEMENTS

- **First Class Graduate:** B.Sc. Business Administration, Bowen University, CGPA 4.68/5.00.
- **Corporate Experience:** Financial operations and reporting experience at Vitafoam Nigeria Plc.
- **Business Ownership:** Founded Sneaker Planet, an online retail business serving 500+ customers.
- **Process Improvement:** Co-created the Digital by Default initiative at Vitafoam Nigeria Plc.
- **Professional Development:** Certified in Data Analytics, AI & Automation, and Advanced Microsoft Office.

---

## WHAT I DO

- **Data Analysis:** Analyze business data to identify trends and generate insights.
- **Financial Analysis:** Support financial reporting, reconciliation, and performance monitoring.
- **Business Intelligence:** Build reports and visualizations using Power BI and Excel.
- **Business Analysis:** Identify process inefficiencies and recommend improvements.
- **Data Management:** Query, organize, and retrieve structured data using SQL.

---

## TECHNICAL SKILLS

| **Category** | **Tools & Skills** |
|---|---|
| Data Analysis | Microsoft Excel |
| Data Visualization | Power BI |
| Database | SQL, MySQL |
| ERP Systems | Sage X3 |
| Financial Analysis | Reconciliation, Financial Reporting |
| Automation | Zapier, Make, n8n |
| Productivity | Microsoft 365 |

---

## SOFT SKILLS

- Analytical Thinking
- Problem Solving
- Attention to Detail
- Business Communication
- Critical Thinking
- Team Collaboration
- Adaptability
- Entrepreneurial Thinking

---

# MY PROJECTS

## CASE STUDY 1: RETAIL AND PRODUCT PERFORMANCE INTELLIGENCE ANALYSIS

![Retail Sales Analysis Dashboard](PowerBI.JPG)

### Retail Sales Analysis Dashboard

**Tech Stack:** Power BI, Power Query, DAX, Data Modelling, Dashboard Design.

Before building the dashboard, I cleaned the raw sales file: removed 60 duplicate rows, converted text values such as "$12.50" into numbers, unified three different date formats, and handled missing values, leaving 2,985 analysis-ready rows.

The data was then loaded into Power BI, where DAX measures powered the KPI cards, the profit margin, and the comparisons against the prior year and prior month. Bar charts, a donut chart, and trend lines were arranged on a navigable report page to tell the story from headline numbers down to product level.

### Business Problem

Management needed one place to see how sales, profit, and quantity were performing from 2015 to 2018, which regions, categories, and products were driving results, and how performance changed through the year.

Without that view, it was hard to tell which parts of the business were growing profit and which were only adding sales.

### Executive Summary

Using Power BI, I built a Retail Sales Analysis dashboard covering 2015 to 2018. It shows **$795,066 in sales, $104,313 in profit, and 22,449 units sold**, at a **13% profit margin**, with sales up **33.0% on the prior year**.

The analysis showed that Technology drives most of the profit, that Furniture sells a lot but earns very little, that the East and West regions bring in about 59% of revenue, and that sales peak sharply in November.

### Key Insights

#### 1. Headline Performance

| **Metric** | **Performance** | **Change vs PY** | **Change vs PM** |
|---|---:|---:|---:|
| Total Sales | $795,066 | +33.0% | -27.5% |
| Total Profit | $104,313 | +20.6% | -13.1% |
| Quantity Sold | 22,449 units | +35.4% | -12.1% |
| Profit Margin | 13% | - | - |

Sales, profit, and quantity are all well ahead of the prior year. Profit grew more slowly than sales, which means each extra dollar of sales is earning slightly less profit than before.

The month-over-month dips follow the November peak and are consistent with the seasonal pattern in the data.

#### 2. Category Performance

| **Category** | **Sales** | **Profit** |
|---|---:|---:|
| Technology | $325,984 | $59,024 |
| Furniture | $247,276 | $11,527 |
| Office Supplies | $221,806 | $33,762 |

Technology brings in about 41% of sales but about 57% of profit, at an 18.1% margin.

Furniture is the second-biggest seller yet earns only a 4.7% margin. Office Supplies sells the least but makes about three times Furniture's profit, at a 15.2% margin.

#### 3. Regional Performance

**Revenue:**

| **Region** | **Revenue** |
|---|---:|
| East | $246,511 |
| West | $225,816 |
| South | $168,436 |
| Central | $152,826 |

**Units Sold:**

| **Region** | **Units Sold** |
|---|---:|
| West | 7,409 |
| East | 5,958 |
| Central | 5,161 |
| South | 3,828 |

East and West together generate about 59% of revenue.

West sells the most units, but East earns more revenue, about $41 per unit compared with about $30 in West.

A small "Unknown" region ($1,477 in sales and 93 units) is made up of records with no region assigned and should be matched to a region.

#### 4. Product Performance

**Top 5 Products by Revenue:**

| **Product** | **Revenue** |
|---|---:|
| Hon | $61,564 |
| Canon | $51,047 |
| Global | $40,946 |
| GBC | $32,753 |
| Cisco | $30,817 |

**Top 5 Products by Quantity:**

| **Product** | **Quantity Sold** |
|---|---:|
| Xerox | 2,028 |
| Avery | 1,168 |
| Newell | 714 |
| Global | 655 |
| Fellowes | 646 |

Xerox sells the most units but does not appear in the revenue top 5, which points to a high-volume, low-price product.

Global is the only product in both top 5 lists.

#### 5. Yearly Profit Trend

| **Year** | **Profit** |
|---|---:|
| 2015 | $24,388 |
| 2016 | $20,573 |
| 2017 | $26,901 |
| 2018 | $32,451 |

Profit fell about 16% in 2016, then grew two years in a row. 2018 was the strongest year, up 20.6% on 2017.

#### 6. Seasonality

| **Metric** | **Month** | **Revenue** | **Units** |
|---|---|---:|---:|
| Highest Revenue | November | $145,554 | 3,515 |
| Lowest Revenue | February | $21,968 | 677 |

November revenue is about 6.6 times February's, a swing big enough to plan stock, staffing, and promotions around.

### Recommendations

- Protect and grow Technology, the category that delivers about 57% of profit.
- Review pricing, discounts, and supplier costs in Furniture to lift its 4.7% margin.
- Prepare stock and campaigns ahead of the autumn peak, and use promotions to lift the weak early months, especially February.
- Study why East earns more per unit than West, and apply that pricing and product mix in West, the volume leader.
- Keep Hon, Canon, and Global well stocked as the top revenue products, and use Xerox as a traffic builder to upsell higher-value items.
- Assign the "Unknown" region records to a region so regional reporting is complete.

---

## CASE STUDY 2: BUSINESS ANALYSIS BREAKDOWN - INTERACTIVE SALES PERFORMANCE DASHBOARD

![Business Analysis Breakdown Dashboard](Excel.JPG)

### Business Analysis Breakdown Dashboard

**Tech Stack:** Excel, PivotTables, PivotCharts, Slicers, Formulas, Dashboard Design.

The sales data was cleaned and prepared first, then summarized with PivotTables.

PivotCharts and KPI cards were arranged on a single page, and three slicers (Category, Region, and Year) were connected to every chart and KPI card, so the whole dashboard updates together when a filter is clicked.

The result is a clean, one-page report that a sales team can explore without needing to build anything new.

### Business Problem

The sales team needed one place to review business performance from 2015 to 2018 without waiting for a new report every time a question came up.

They wanted to see the headline numbers, how sales moved through the year, which categories and regions were doing the heavy lifting, and to be able to filter by year, region, and category on their own.

### Executive Summary

Using Excel, I built an interactive Business Analysis Breakdown dashboard covering the 2015 to 2018 business period.

It tracks **$795,066 in sales, $104,313 in profit (a 13.1% margin), 2,290 orders, and an average order value of $347.19**.

The analysis showed that Technology is the largest category, that East and West together bring in about 60% of sales, and that sales are strongly seasonal, peaking in November at $145,554 and bottoming out in February at $21,968.

### Key Insights

#### 1. Headline Performance

| **Metric** | **Value** |
|---|---:|
| Total Sales | $795,066 |
| Total Profit | $104,313 |
| Profit Margin | 13.1% |
| Total Orders | 2,290 |
| Average Order Value | $347.19 |

The business keeps roughly 13 cents of profit from every dollar of sales.

The four KPI cards give the team the full picture before they use the slicers to drill into a specific year, region, or category.

#### 2. Category Performance

| **Category** | **Sales** | **Share of Sales** |
|---|---:|---:|
| Technology | $325,984 | 41% |
| Furniture | $247,276 | 31% |
| Office Supplies | $221,806 | 28% |

Technology is the clear leader.

Selecting each category in the slicer also shows that Technology delivers $59,024 in profit at an 18.1% margin, while Furniture, the second-largest seller, earns only $11,527, a margin of just 4.7%.

Office Supplies sells the least but earns about three times Furniture's profit ($33,762).

#### 3. Regional Performance

| **Region** | **Sales** | **Share of Sales** |
|---|---:|---:|
| East | $247,521 | 31% |
| West | $226,207 | 28% |
| South | $168,459 | 21% |
| Central | $152,879 | 19% |

East and West together generate about 60% of sales.

Using the Region slicer, South turns out to have the best margin (16.7%), while East has the lowest (11.3%) despite leading on sales, which makes East the first place to look for savings.

#### 4. Monthly Trend

| **Metric** | **Month** | **Sales** |
|---|---|---:|
| Highest Sales | November | $145,554 |
| Lowest Sales | February | $21,968 |

November sales are about 6.6 times February's, and 51% of all sales fall between September and December.

A swing this large is worth planning stock, staffing, and promotions around.

#### 5. Year-over-Year Performance

Using the Year slicer:

| **Year** | **Sales** |
|---|---:|
| 2015 | $176,525 |
| 2016 | $157,518 |
| 2017 | $197,862 |
| 2018 | $263,161 |

Sales dipped about 11% in 2016, then grew two years in a row, with 2018 up 33% on 2017.

Orders rose from 462 in 2015 to 791 in 2018, while the average order value slipped from $382 to $333, which means the growth is coming from more orders, not bigger ones.

### Recommendations

- Protect and grow Technology, the category that drives the most sales and the strongest margin.
- Review pricing, discounting, and costs in Furniture to lift its 4.7% margin.
- Investigate costs and discounting in the East region, where sales are highest but the margin is lowest.
- Plan stock and campaigns ahead of the September to December peak, and run promotions to lift the weak early months.
- Work on raising average order value through bundles and upsells, now that order volume is growing.

---

## CASE STUDY 3: SQL ANALYSIS OF E-COMMERCE SALES, CUSTOMERS AND TOP BUYERS

![SQL Top 5 Buyers Query Result](q01.png)

### SQL Top 5 Buyers Query Result

**Tech Stack:** SQL, MySQL, MySQL Workbench.

### Business Problem

An online shop stores its customers, products, orders, and order items in separate tables, which makes it hard to answer everyday business questions quickly:

- Who are our best customers?
- Which product categories earn the most?
- Which orders are cancelled?
- Which customers signed up but never bought anything?

Scanning rows by hand is slow and error-prone, so this project moved the data into a relational database and answered those questions directly with SQL.

### Database Setup

- Created a dedicated database called `ecommerce_db`.
- Created four related tables: `customers`, `products`, `orders`, and `order_items`, using primary keys and foreign keys to link them.
- Inserted a sample e-commerce dataset of 40 customers, 20 products, 160 orders, and 385 order items.
- Ran a quick count query to confirm every table loaded correctly.

Splitting the data into four linked tables means each customer and product is stored only once, and orders simply point back to them.

This is how real transactional databases are organized, and it is why joins are needed to answer cross-table questions.

### Analysis Approach

I wrote **22 documented SQL queries** in three groups.

#### 1. Filtering and Sorting Records

**SQL Concepts:** `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`.

```sql
SELECT product_name, category, price
FROM products
WHERE price > 50
ORDER BY price DESC;
```

Also used `IN`, `BETWEEN`, and `LIKE` to combine conditions, and `LIMIT` to build Top 5 and Bottom 5 lists.

#### 2. Summarizing Metrics

**SQL Concepts:** `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`.

```sql
SELECT
    p.category,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM order_items AS oi
INNER JOIN products AS p
    ON oi.product_id = p.product_id
INNER JOIN orders AS o
    ON oi.order_id = o.order_id
WHERE o.status <> 'Cancelled'
GROUP BY p.category
HAVING SUM(oi.quantity * oi.unit_price) > 6000
ORDER BY revenue DESC;
```

#### 3. Combining Customer and Order Tables

**SQL Concepts:** `INNER JOIN`, `LEFT JOIN`, `GROUP BY`, `ORDER BY`.

**Query 1: Identify the Top 5 Buyers**

```sql
SELECT
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.country,
    COUNT(DISTINCT o.order_id) AS number_of_orders,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_spent
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id
INNER JOIN order_items AS oi
    ON o.order_id = oi.order_id
WHERE o.status <> 'Cancelled'
GROUP BY
    c.customer_id,
    c.first_name,
    c.last_name,
    c.country
ORDER BY total_spent DESC
LIMIT 5;
```

**Query 2: Identify Customers Who Have Never Ordered**

```sql
SELECT
    c.customer_id,
    c.first_name,
    c.last_name,
    c.city
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### Executive Summary

I built a relational e-commerce database in MySQL and used SQL to analyze sales, products, and customers.

Revenue, excluding cancelled orders, came to **$72,656.95 across 160 orders**.

The analysis showed that Electronics earns about 70% of revenue, that the top 5 buyers account for 43% of it, and that 12 of the 40 customers (30%) have never placed an order.

### Key Findings

#### 1. Revenue Is Concentrated in Electronics

| **Category** | **Revenue** |
|---|---:|
| Electronics | $50,666.12 |
| Fashion | $10,195.11 |
| Sports | $6,098.50 |
| Home & Kitchen | $5,309.12 |
| Stationery | $388.10 |

**Electronics Performance:**
- Revenue: $50,666.12
- Items Sold: 261
- Average Unit Price: $198.73

Electronics brings in about 69.7% of revenue.

Only Electronics, Fashion, and Sports pass the $6,000 mark.

The best-selling products by units sold are the Laptop 14-inch (68), Yoga Mat (64), and Bluetooth Headphones (61), so the single most expensive product is also the top seller.

#### 2. The Top Buyers Drive a Large Share of Revenue

| **Customer** | **Country** | **Orders** | **Total Spent** |
|---|---|---:|---:|
| Zainab Abubakar | Ghana | 8 | $7,808.99 |
| Mary Ogunleye | Kenya | 8 | $6,329.89 |
| Seun Nwosu | Ghana | 9 | $6,014.38 |
| Bola Bello | Nigeria | 10 | $5,682.52 |
| Chioma Bello | Ghana | 13 | $5,439.56 |

These five customers spend **$31,275, about 43% of all revenue**.

The most frequent buyer, Chioma Bello, with 13 orders, ranks only fifth on spend, which shows that order count and order value are two different measures of a good customer.

#### 3. Many Customers Have Never Bought

| **Customer Status** | **Number of Customers** |
|---|---:|
| Customers Who Have Ordered | 28 |
| Customers Who Have Never Ordered | 12 |
| Total Customers | 40 |

**30% of the customer base has never placed an order.**

An `INNER JOIN` returns only the 28 customers who have orders, while a `LEFT JOIN` returns all 40. The difference is exactly the 12 sign-ups who have not bought anything yet.

#### 4. Order Status and Customer Base

**Order Status:**

| **Order Status** | **Number of Orders** |
|---|---:|
| Delivered | 118 |
| Cancelled | 19 |
| Shipped | 15 |
| Pending | 8 |

Cancelled orders make up **11.9% of all orders**.

**Customers by Country:**

| **Country** | **Number of Customers** |
|---|---:|
| Nigeria | 22 |
| Ghana | 12 |
| Kenya | 4 |
| United Kingdom | 1 |
| United States | 1 |

Additional finding: **4 customers placed more than 9 orders.**

Nearly three quarters of orders are delivered, and the customer base is concentrated in Nigeria and Ghana.

### SQL Skills Demonstrated

- Database Management: `CREATE DATABASE`, `CREATE TABLE`.
- Data Relationships: `PRIMARY KEY`, `FOREIGN KEY`.
- Data Insertion: `INSERT INTO`.
- Data Retrieval: `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`.
- Filtering: `IN`, `BETWEEN`, `LIKE`.
- Aggregate Functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.
- Grouping: `GROUP BY`, `HAVING`.
- Table Joins: `INNER JOIN`, `LEFT JOIN`.
- Advanced Queries: `UNION ALL`, Subqueries.

### Recommendations

- **Focus on Electronics:** Maintain product availability and monitor the category responsible for approximately 70% of revenue.
- **Retain High-Value Customers:** Develop customer retention strategies for the five buyers contributing approximately 43% of revenue.
- **Convert Inactive Customers:** Investigate why 12 registered customers have never purchased and introduce targeted engagement campaigns.
- **Reduce Order Cancellations:** Investigate the reasons behind the 19 cancelled orders and identify opportunities to improve order completion.
- **Monitor Customer Purchasing Behaviour:** Track both order frequency and total customer spending to understand customer value more accurately.


---

## 📬 LET'S CONNECT

I'm open to opportunities where I can apply my skills in **Data Analytics, Financial Analysis, Business Intelligence, and Business Process Improvement**.

I'm interested in connecting with professionals, recruiters, and organizations working with data, finance, technology, and business operations.

- **Email:** [ayotomidegbadamosi@gmail.com](mailto:ayotomidegbadamosi@gmail.com)
- **Phone:** +234 811 584 8109
- **Location:** Lagos, Nigeria
- **LinkedIn:** [Connect with me on LinkedIn](https://www.linkedin.com/in/ayotomide-gbadamosi-atg-877864246/)

---

### **AREAS OF INTEREST**

`Data Analytics` `Financial Analytics` `Business Intelligence` `Business Analysis` `Power BI` `Microsoft Excel` `SQL` `ERP Systems` `Business Process Improvement`

---

**Thank you for visiting my portfolio!**

*Ayotomide Ezekiel Gbadamosi | Data Analyst*
