# 📊 MongoDB: Aggregation – Grouping & Reporting

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Aggregation%20Grouping-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

The Aggregation Pipeline is one of the most powerful features of MongoDB.

In this problem we will practice a very common interview pattern:

- Filtering data (`$match`)
- Grouping data (`$group`)
- Sorting results (`$sort`)
- Limiting output (`$limit`)
- Projecting fields (`$project`)

This is extremely useful for building reports and dashboards.

---

## 🗄️ Sample Collection: `orders`

```json
[
  { "_id": 1, "customer": "Rahul", "city": "Delhi", "amount": 2500, "status": "delivered", "category": "Electronics" },
  { "_id": 2, "customer": "Priya", "city": "Mumbai", "amount": 1800, "status": "pending", "category": "Fashion" },
  { "_id": 3, "customer": "Amit", "city": "Delhi", "amount": 3200, "status": "delivered", "category": "Electronics" },
  { "_id": 4, "customer": "Sneha", "city": "Bangalore", "amount": 1500, "status": "cancelled", "category": "Fashion" },
  { "_id": 5, "customer": "Vikram", "city": "Delhi", "amount": 4100, "status": "delivered", "category": "Electronics" },
  { "_id": 6, "customer": "Neha", "city": "Mumbai", "amount": 2200, "status": "delivered", "category": "Home" },
  { "_id": 7, "customer": "Karan", "city": "Delhi", "amount": 1700, "status": "pending", "category": "Fashion" },
  { "_id": 8, "customer": "Anjali", "city": "Pune", "amount": 2900, "status": "delivered", "category": "Electronics" },
  { "_id": 9, "customer": "Rohan", "city": "Mumbai", "amount": 1200, "status": "cancelled", "category": "Home" },
  { "_id": 10, "customer": "Meera", "city": "Bangalore", "amount": 3500, "status": "delivered", "category": "Electronics" }
]
```

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Total revenue by city (only delivered orders)

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  {
    $group: {
      _id: "$city",
      totalRevenue: { $sum: "$amount" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { totalRevenue: -1 } }
])
```

---

### 🔹 Task 2: Average order value by category

```js
db.orders.aggregate([
  {
    $group: {
      _id: "$category",
      averageAmount: { $avg: "$amount" },
      totalOrders: { $sum: 1 }
    }
  },
  { $sort: { averageAmount: -1 } }
])
```

---

### 🔹 Task 3: Top 3 customers by total spending

```js
db.orders.aggregate([
  {
    $group: {
      _id: "$customer",
      totalSpent: { $sum: "$amount" },
      orders: { $sum: 1 }
    }
  },
  { $sort: { totalSpent: -1 } },
  { $limit: 3 }
])
```

---

### 🔹 Task 4: Count of orders by status

```js
db.orders.aggregate([
  {
    $group: {
      _id: "$status",
      count: { $sum: 1 }
    }
  },
  { $sort: { count: -1 } }
])
```

---

### 🔹 Task 5: Clean report with renamed fields

```js
db.orders.aggregate([
  { $match: { status: "delivered" } },
  {
    $group: {
      _id: "$city",
      revenue: { $sum: "$amount" },
      orders: { $sum: 1 }
    }
  },
  {
    $project: {
      _id: 0,
      city: "$_id",
      revenue: 1,
      orders: 1,
      averageOrderValue: { $round: [{ $divide: ["$revenue", "$orders"] }, 2] }
    }
  },
  { $sort: { revenue: -1 } }
])
```

---

### 🔹 Task 6: Group by multiple fields (city + category)

```js
db.orders.aggregate([
  {
    $group: {
      _id: {
        city: "$city",
        category: "$category"
      },
      totalAmount: { $sum: "$amount" },
      count: { $sum: 1 }
    }
  },
  { $sort: { "_id.city": 1, totalAmount: -1 } }
])
```

---

## 💡 Key Takeaways

- Always put `$match` as early as possible (improves performance).
- `$group` requires an `_id` field (this is how documents are grouped).
- `$sum: 1` is the standard way to count documents.
- Use `$project` to clean and rename fields for better output.
- `$sort` + `$limit` is very common for “Top N” reports.

---

## 🔥 Bonus Challenge

Write an aggregation that shows:

- Only delivered orders
- Grouped by category
- Total revenue and number of orders
- Average order value (rounded to 2 decimal places)
- Sorted by total revenue (highest first)
```
