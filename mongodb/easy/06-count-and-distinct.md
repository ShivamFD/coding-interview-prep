# 🔢 MongoDB: Counting Documents & Distinct Values

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Count%20%26%20Distinct-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Two very useful operations in MongoDB are:

| Method                    | Purpose                                      |
|---------------------------|----------------------------------------------|
| `countDocuments()`        | Counts the number of documents matching a filter |
| `distinct()`              | Returns an array of unique values for a field |

These are commonly used for analytics, dashboards, and reports.

---

## 🗄️ Sample Collection: `products`

```json
[
  { "_id": 1, "name": "Laptop", "category": "Electronics", "price": 55000, "brand": "Dell" },
  { "_id": 2, "name": "Mobile", "category": "Electronics", "price": 25000, "brand": "Samsung" },
  { "_id": 3, "name": "Headphones", "category": "Electronics", "price": 2000, "brand": "Sony" },
  { "_id": 4, "name": "Shirt", "category": "Fashion", "price": 1200, "brand": "Nike" },
  { "_id": 5, "name": "Jeans", "category": "Fashion", "price": 2500, "brand": "Levis" },
  { "_id": 6, "name": "Book", "category": "Education", "price": 500, "brand": "Penguin" },
  { "_id": 7, "name": "Watch", "category": "Electronics", "price": 8000, "brand": "Apple" },
  { "_id": 8, "name": "Shoes", "category": "Fashion", "price": 3500, "brand": "Nike" }
]
```

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Count total number of products

```js
db.products.countDocuments({})
```

---

### 🔹 Task 2: Count products in Electronics category

```js
db.products.countDocuments({ category: "Electronics" })
```

---

### 🔹 Task 3: Count products with price greater than 5000

```js
db.products.countDocuments({ price: { $gt: 5000 } })
```

---

### 🔹 Task 4: Count products that belong to Fashion and cost less than 3000

```js
db.products.countDocuments({
  category: "Fashion",
  price: { $lt: 3000 }
})
```

---

### 🔹 Task 5: Get all unique categories

```js
db.products.distinct("category")
```

**Output:**
```js
["Electronics", "Fashion", "Education"]
```

---

### 🔹 Task 6: Get all unique brands

```js
db.products.distinct("brand")
```

---

### 🔹 Task 7: Get unique brands only from Electronics category

```js
db.products.distinct("brand", { category: "Electronics" })
```

---

### 🔹 Task 8: Practical Example – Count + Distinct together

```js
// How many products are there?
const total = db.products.countDocuments({});

// How many unique categories?
const categories = db.products.distinct("category");

print(`Total Products: ${total}`);
print(`Unique Categories: ${categories.length}`);
print(categories);
```

---

## 💡 Key Takeaways

- Prefer `countDocuments()` over the old `count()` method.
- `countDocuments({})` gives the total number of documents in the collection.
- `distinct()` returns an array of unique values.
- You can pass a filter as the second argument to `distinct()`.
- These methods are very useful for building filters, dashboards, and reports.

---

## 🔥 Bonus Challenge

Write queries for the following:

1. Count how many products have the brand "Nike"
2. Get all unique price values
3. Count products that are either Electronics or Fashion and have price ≥ 2000
```
