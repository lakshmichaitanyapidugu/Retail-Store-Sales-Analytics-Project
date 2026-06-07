# Retail-Store-Sales-Analytics-Project
## Project Overview

This project simulates a retail store database using MySQL and performs sales analytics using SQL.
The project demonstrates fundamental and intermediate SQL concepts such as table creation, data insertion, filtering, joins, aggregations, subqueries, Common Table Expressions (CTEs), window functions, and business KPI analysis.

## Database Schema

The database consists of four tables:

### Customers
Stores customer information.

| Column        | Description                |
| ------------- | -------------------------- |
| customer_id   | Unique customer identifier |
| customer_name | Customer name              |
| email         | Customer email             |
| city          | Customer city              |

### Products
Stores product information.

| Column       | Description               |
| ------------ | ------------------------- |
| product_id   | Unique product identifier |
| product_name | Product name              |
| category     | Product category          |
| price        | Product price             |
| stock        | Available inventory       |

### Orders

Stores order transactions.
| Column      | Description                   |
| ----------- | ----------------------------- |
| order_id    | Unique order identifier       |
| customer_id | Customer who placed the order |
| order_date  | Date of purchase              |

### Order Details
Stores product quantities purchased in each order.

| Column     | Description              |
| ---------- | ------------------------ |
| detail_id  | Unique detail identifier |
| order_id   | Related order            |
| product_id | Purchased product        |
| quantity   | Quantity ordered         |


# SQL Concepts Demonstrated
* CREATE DATABASE
* CREATE TABLE
* PRIMARY KEY
* FOREIGN KEY
* INSERT
* SELECT
* WHERE
* ORDER BY
* UPDATE
* DELETE
* Aggregate Functions
* GROUP BY
* HAVING
* INNER JOIN
* CASE WHEN
* Subqueries
* Common Table Expressions (CTEs)
* Window Functions
* RANK()
* DENSE_RANK()

# Query Explanations
create database retail_store;
use retail_store;
create table customers(
customer_id int primary key,
customer_name varchar(100) not null,
email varchar(100) unique,
city varchar(50)); 

CREATE TABLE products(
product_id INT PRIMARY KEY,
product_name VARCHAR(100), category VARCHAR(50),
price DECIMAL(10,2), 
stock INT );

CREATE TABLE orders( order_id INT PRIMARY KEY,
customer_id INT,
order_date DATE, 
FOREIGN KEY(customer_id) REFERENCES customers(customer_id) );

CREATE TABLE order_details( 
detail_id INT PRIMARY KEY, 
order_id INT,
product_id INT,
quantity INT,
FOREIGN KEY(order_id) REFERENCES orders(order_id), 
FOREIGN KEY(product_id) REFERENCES products(product_id) ); 

INSERT INTO customers VALUES 
(1,'John','john@gmail.com','Mumbai'), 
(2,'Alice','alice@gmail.com','Delhi'), 
(3,'Bob','bob@gmail.com','Hyderabad'), 
(4,'David','david@gmail.com','Chennai'), 
(5,'Emma','emma@gmail.com','Bangalore'); 

INSERT INTO products VALUES 
(101,'Laptop','Electronics',50000,10),
(102,'Phone','Electronics',30000,15),
(103,'Headphones','Accessories',2000,50),
(104,'Mouse','Accessories',800,100), 
(105,'Keyboard','Accessories',1500,40); 

INSERT INTO orders VALUES
(1,1,'2025-01-05'),
(2,2,'2025-01-08'),
(3,1,'2025-02-10'), 
(4,3,'2025-02-15'), 
(5,2,'2025-03-01'); 

INSERT INTO order_details VALUES
(1,1,101,1),
(2,2,102,1),
(3,3,103,3),
(4,4,102,2),
(5,5,105,2); 

-- View Customers--
Concepts used: Select
select * from customers

-- view products-- 
Concepts used: Select

SELECT * FROM products;

-- Products Above ₹10,000--
Concepts used: Where
SELECT * FROM products WHERE price > 10000; 

-- Sort Products by Price-- 
Concepts used: Order by
SELECT * FROM products ORDER BY price DESC;

-- Update Stock-- 
Concepts used: Update
UPDATE products 
SET stock = 20
WHERE product_id = 101; 

-- Delete Customer-- 
Concepts used: Delete
DELETE FROM customers WHERE customer_id = 5; 

-- Total Products--
Concepts used: Count(*)
SELECT COUNT(*) FROM products;
SELECT * FROM products; 

-- Average Product Price-- 
Concepts used: AGG-Avg
SELECT AVG(price) FROM products;

-- Highest Product Price-- 
Concepts used: AGG-Max
SELECT MAX(price) FROM products;

-- Revenue by Category-- 
Concepts used: Join
SELECT p.category, SUM(p.price * od.quantity) revenue 
FROM products p 
JOIN order_details od 
ON p.product_id = od.product_id
GROUP BY p.category;

-- Customers With More Than One Order--
Concepts used: Group by,having
SELECT customer_id, COUNT(*) total_orders FROM orders 
GROUP BY customer_id 
HAVING COUNT(*) > 1; 

-- Customer Orders-- 
Concepts used: Join
SELECT c.customer_name, o.order_id,o.order_date 
FROM customers c 
JOIN orders o
ON c.customer_id = o.customer_id; 

-- Product Categories-- 
Concepts used: Case
SELECT product_name, price, 
CASE WHEN price > 40000 THEN 'Premium' 
WHEN price > 5000 THEN 'Medium' 
ELSE 'Budget' 
END AS product_type
FROM products; 

--Products Above Average Price-- 
Concepts used: Sub queries
SELECT * FROM products WHERE price > (SELECT AVG(price) FROM products); 

-- CTE-- 
Concepts used: CTE
WITH product_sales AS (
SELECT product_id, SUM(quantity) total_qty FROM order_details 
GROUP BY product_id )
SELECT * FROM product_sales;

-- Customer Spending Rank-- 
Concepts used: Window function-Rank
SELECT c.customer_name, SUM(p.price * od.quantity) spending,
RANK() OVER(ORDER BY SUM(p.price * od.quantity) DESC) spending_rank
FROM customers c 
JOIN orders o ON c.customer_id = o.customer_id 
JOIN order_details od ON o.order_id = od.order_id 
JOIN products p ON od.product_id = p.product_id 
GROUP BY c.customer_name; 

-- BUSINESS ANALYSIS QUERIES-- 

-- Total Revenue-- 
SELECT SUM(p.price * od.quantity) total_revenue 
FROM products p
JOIN order_details od 
ON p.product_id = od.product_id;

-- Top 5 Customers--
SELECT c.customer_name, SUM(p.price * od.quantity) spending FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
JOIN order_details od ON o.order_id = od.order_id
JOIN products p ON od.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY spending DESC 
LIMIT 5; 

-- Top Selling Products--
SELECT p.product_name, SUM(od.quantity) units_sold FROM products p 
JOIN order_details od ON p.product_id = od.product_id 
GROUP BY p.product_name 
ORDER BY units_sold DESC;

-- Revenue by Category--
SELECT p.category, SUM(p.price * od.quantity) revenue FROM products p 
JOIN order_details od ON p.product_id = od.product_id 
GROUP BY p.category;

-- Customers With No Orders-- 
SELECT c.customer_name FROM customers c 
LEFT JOIN orders o ON c.customer_id = o.customer_id 
WHERE o.order_id IS NULL; 

-- Products Needing Restock-- 
SELECT *FROM products WHERE stock < 20; 

-- Customer Ranking by Spending--
SELECT c.customer_name, SUM(p.price * od.quantity) spending,
DENSE_RANK() OVER(ORDER BY SUM(p.price * od.quantity) DESC) customer_rank 
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_details od ON o.order_id = od.order_id 
JOIN products p ON od.product_id = p.product_id 
GROUP BY c.customer_name;

### SQL Skills
* Database Design
* Relational Modeling
* CRUD Operations
* Joins
* Aggregations
* Subqueries
* CTEs
* Window Functions
* Business Analytics

### Analytical Skills
* Revenue Analysis
* Customer Segmentation
* Product Performance Analysis
* Inventory Analysis
* KPI Reporting

# Tools Used
* MySQL Workbench
* SQL
* GitHub

# Future Improvements
* Add Monthly Revenue Trend Analysis
* Add Average Order Value KPI
* Add Views and Indexes
* Connect Project to Power BI Dashboard
* Expand Dataset with More Transactions
