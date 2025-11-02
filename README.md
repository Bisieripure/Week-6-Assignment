# 📝 **Assignment: Joins and Relationships**

## 🎯 **Learning Objectives**
* ➕ Understand and implement **INNER JOIN**, **LEFT JOIN**, and **RIGHT JOIN** in SQL.
* 👨‍💻 Retrieve data from multiple related tables using SQL queries.
* 🔗 Explore relationships between different tables (e.g., employees, products, orders).
* 💻 Practice real-world SQL scenarios that involve combining tables and retrieving relevant data.

---

## 📋 **What You'll Need**
* 💻 A computer with internet access.
* ✍️ A code editor (e.g., Visual Studio Code).
* 🖥️ MySQL Workbench or another SQL database environment.

---

## 📝 **Submission Instructions**  
📂 Write all your SQL queries in the **answers.sql** file.  
✍️ Answer each question concisely and make sure your queries are clear and correct.  
🗣️ Structure your responses clearly, and use comments if necessary to explain your approach.

---

## 📚 **Assignment Questions**

# 🧮 SQL JOIN Practice Assignment

## 📚 Overview
This assignment demonstrates how to use different types of SQL JOIN operations — **INNER JOIN**, **LEFT JOIN**, and **RIGHT JOIN** — to retrieve and combine data from multiple related tables.

It is designed for hands-on practice using **MySQL Workbench** or any other SQL database environment.

---

## 🎯 Learning Objectives
- ✅ Understand and implement `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN` in SQL.  
- 👨‍💻 Retrieve data from multiple related tables using SQL queries.  
- 🔗 Explore relationships between tables (e.g., employees, offices, products, orders).  
- 💻 Practice real-world SQL scenarios involving table joins.  

---

## 🧩 Questions & Queries

### **Question 1 – INNER JOIN**
Retrieve `firstName`, `lastName`, `email`, and `officeCode` of all employees using an INNER JOIN between `employees` and `offices`.

```sql
SELECT 
    e.firstName,
    e.lastName,
    e.email,
    o.officeCode
FROM employees AS e
INNER JOIN offices AS o
    ON e.officeCode = o.officeCode;


---

### **Question 2 🛍️**  
**Write an SQL query** to get the **productName**, **productVendor**, and **productLine** from the **products** table.  
Use a **LEFT JOIN** to combine the **products** table with the **productlines** table using the **productLine** column.

---
SELECT 
    p.productName,
    p.productVendor,
    pl.productLine
FROM products AS p
LEFT JOIN productlines AS pl
    ON p.productLine = pl.productLine;


### **Question 3 📦**  
**Write an SQL query** to retrieve the **orderDate**, **shippedDate**, **status**, and **customerNumber** for the first 10 orders.  
Use a **RIGHT JOIN** to combine the **customers** table with the **orders** table using the **customerNumber** column.

SELECT 
    o.orderDate,
    o.shippedDate,
    o.status,
    o.customerNumber
FROM customers AS c
RIGHT JOIN orders AS o
    ON c.customerNumber = o.customerNumber
LIMIT 10;

GSQL-Joins-Assignment/
│
├── answers.sql      # Contains all SQL JOIN queries
└── README.md         # Project overview and instructions

