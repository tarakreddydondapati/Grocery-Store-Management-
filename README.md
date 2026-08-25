# 🛒 Grocery Store SQL Project

A relational database project for a grocery store, built to practice database design and SQL-based business analysis. The project models suppliers, products, categories, employees, customers, and orders, then answers real-world business questions using SQL queries.

## 📌 Overview

This project simulates a grocery store's backend database. It covers:
- Designing a normalized relational schema with foreign key relationships
- Cleaning and transforming raw data (e.g., fixing date formats)
- Writing analytical SQL queries to derive business insights across customers, products, sales trends, suppliers, and employees

## 🗂️ Database Schema

The database (`Grocery`) consists of 7 tables:

| Table | Description |
|---|---|
| `supplier` | Stores supplier details (ID, name, address) |
| `categories` | Product category information |
| `employees` | Employee records with hire dates |
| `customers` | Customer details |
| `products` | Product catalog, linked to suppliers and categories |
| `orders` | Order-level data, linked to customers and employees |
| `order_details` | Line-item details for each order (quantity, price) |

### Entity Relationships
- `products` → `supplier` (many-to-one)
- `products` → `categories` (many-to-one)
- `orders` → `customers` (many-to-one)
- `orders` → `employees` (many-to-one)
- `order_details` → `orders` (many-to-one)
- `order_details` → `products` (many-to-one)

All foreign keys use `ON UPDATE CASCADE` and `ON DELETE CASCADE`.

## 🧹 Data Cleaning

- Converted the `OrderDate` column from text (`MM/DD/YYYY`) to a proper `DATE` type using `STR_TO_DATE` and `DATE_FORMAT`.

## 📊 Business Analysis

The project answers questions across six key areas:

1. **Customer Insights** — unique customers, top customers by order count and spend, average purchase value
2. **Product Performance** — products per category, average price by category, best-selling products by quantity and revenue, sales by category/supplier
3. **Sales & Order Trends** — total orders, average order value, busiest order dates, monthly trends, weekday vs. weekend patterns
4. **Supplier Contribution** — supplier count, top suppliers by product count, average price, and revenue
5. **Employee Performance** — orders handled per employee, total and average sales value per employee
6. **Order Details Deep Dive** — quantity vs. price relationships, average quantity per product, unit price variation

## 🛠️ Tech Stack

- **Database:** MySQL
- **Tools:** MySQL Workbench (or any MySQL-compatible client)

## ▶️ How to Run

1. Clone this repository.
2. Open the `.sql` file in MySQL Workbench or your preferred client.
3. Run the script top to bottom — it creates the `Grocery` database, tables, sample employee data, and then runs the analysis queries.
4. Insert your own `supplier`, `categories`, `customers`, `products`, `orders`, and `order_details` data to fully populate the schema (only `employees` sample data is included).

## 📁 File Structure

```
├── Grocery_store_Project.sql   # Full schema, data cleaning, and analysis queries
└── README.md
```

## 🚀 Future Improvements

- Add sample data for all tables (suppliers, products, customers, orders, order details)
- Build a dashboard (Power BI / Tableau) on top of the query outputs
- Add stored procedures/views for the most-used analysis queries
