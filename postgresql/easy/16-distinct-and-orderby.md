# 📋 PostgreSQL: DISTINCT & ORDER BY

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-DISTINCT%20%26%20ORDER%20BY-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Two of the most frequently used clauses in SQL are:

| Clause       | Purpose                                      |
|--------------|----------------------------------------------|
| `DISTINCT`   | Removes duplicate rows from the result       |
| `ORDER BY`   | Sorts the result in ascending or descending order |

These are essential for clean and readable query results.

---

## 🗄️ Dataset: `employees` Table

| id | name     | department | salary | city     |
|:--:|:---------|:-----------|-------:|:---------|
| 1  | Rahul    | IT         | 60000  | Delhi    |
| 2  | Priya    | HR         | 45000  | Mumbai   |
| 3  | Amit     | IT         | 75000  | Delhi    |
| 4  | Sneha    | Finance    | 52000  | Bangalore|
| 5  | Vikram   | IT         | 68000  | Delhi    |
| 6  | Neha     | HR         | 48000  | Mumbai   |
| 7  | Karan    | Finance    | 81000  | Pune     |
| 8  | Anjali   | IT         | 72000  | Delhi    |
| 9  | Rohan    | Marketing  | 51000  | Mumbai   |
| 10 | Meera    | Finance    | 59000  | Bangalore|

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Get all unique departments

```sql
SELECT DISTINCT department
FROM employees;
```

---

### 🔹 Task 2: Get all unique cities

```sql
SELECT DISTINCT city
FROM employees
ORDER BY city;
```

---

### 🔹 Task 3: Sort employees by salary (highest first)

```sql
SELECT name, department, salary
FROM employees
ORDER BY salary DESC;
```

---

### 🔹 Task 4: Sort by department (A-Z) and then by salary (highest first)

```sql
SELECT name, department, salary
FROM employees
ORDER BY department ASC, salary DESC;
```

---

### 🔹 Task 5: Get unique department and city combinations

```sql
SELECT DISTINCT department, city
FROM employees
ORDER BY department, city;
```

---

### 🔹 Task 6: Top 3 highest paid employees

```sql
SELECT name, department, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

---

### 🔹 Task 7: Get employees from Delhi sorted by name

```sql
SELECT name, salary
FROM employees
WHERE city = 'Delhi'
ORDER BY name ASC;
```

---

## 💡 Key Takeaways

- `DISTINCT` removes duplicate rows based on the selected columns.
- `ORDER BY` defaults to ascending order (`ASC`) if not specified.
- You can sort by multiple columns.
- `LIMIT` is often used together with `ORDER BY` to get Top-N results.
- `ORDER BY` happens after `WHERE` and `DISTINCT`.

---

## 🔥 Bonus Challenge

Write a query that shows:

- Unique cities
- Only from the IT and Finance departments
- Sorted in descending order
```
