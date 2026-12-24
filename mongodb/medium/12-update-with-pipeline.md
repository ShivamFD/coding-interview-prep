# 🔄 MongoDB: Update with Aggregation Pipeline

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Update%20with%20Pipeline-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Starting from MongoDB 4.2, we can use an **Aggregation Pipeline** inside `updateOne` and `updateMany`.

This is very powerful because it allows us to:
- Update a field based on the value of another field
- Perform calculations while updating
- Conditionally set values
- Reshape documents during updates

### Traditional vs Pipeline Update

| Traditional Update              | Pipeline Update                          |
|---------------------------------|------------------------------------------|
| Limited operators (`$set`, `$inc`, etc.) | Full aggregation expressions            |
| Cannot use other field values easily | Can reference other fields freely       |
| Harder to do conditional logic  | Easy with `$cond`, `$multiply`, etc.     |

---

## 🗄️ Sample Collection: `products`

```json
[
  { "_id": 1, "name": "Laptop", "price": 50000, "discount": 10, "stock": 25 },
  { "_id": 2, "name": "Mobile", "price": 20000, "discount": 5, "stock": 50 },
  { "_id": 3, "name": "Headphones", "price": 3000, "discount": 15, "stock": 100 },
  { "_id": 4, "name": "Watch", "price": 8000, "discount": 0, "stock": 40 },
  { "_id": 5, "name": "Tablet", "price": 25000, "discount": 8, "stock": 15 }
]
```

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Add a new field `finalPrice` based on price and discount

```js
db.products.updateMany(
  {},
  [
    {
      $set: {
        finalPrice: {
          $subtract: [
            "$price",
            { $multiply: ["$price", { $divide: ["$discount", 100] }] }
          ]
        }
      }
    }
  ]
)
```

---

### 🔹 Task 2: Increase price by 10% for all products

```js
db.products.updateMany(
  {},
  [
    {
      $set: {
        price: { $multiply: ["$price", 1.1] }
      }
    }
  ]
)
```

---

### 🔹 Task 3: Set a `stockStatus` field based on stock quantity

```js
db.products.updateMany(
  {},
  [
    {
      $set: {
        stockStatus: {
          $cond: {
            if: { $gte: ["$stock", 50] },
            then: "In Stock",
            else: {
              $cond: {
                if: { $gte: ["$stock", 20] },
                then: "Low Stock",
                else: "Out of Stock Soon"
              }
            }
          }
        }
      }
    }
  ]
)
```

---

### 🔹 Task 4: Round the `finalPrice` to nearest integer

```js
db.products.updateMany(
  {},
  [
    {
      $set: {
        finalPrice: { $round: ["$finalPrice", 0] }
      }
    }
  ]
)
```

---

### 🔹 Task 5: Remove discount from products that have 0 discount and add a tag

```js
db.products.updateMany(
  { discount: 0 },
  [
    {
      $set: {
        tags: ["no-discount"],
        discount: "$$REMOVE"   // special way to remove a field
      }
    }
  ]
)
```

---

### 🔹 Task 6: Create a summary field with name and final price

```js
db.products.updateMany(
  {},
  [
    {
      $set: {
        summary: {
          $concat: [
            "$name",
            " - ₹",
            { $toString: "$finalPrice" }
          ]
        }
      }
    }
  ]
)
```

---

## 💡 Key Takeaways

- Pipeline updates use an **array** of stages instead of a plain update object.
- You can use almost all aggregation expressions (`$multiply`, `$cond`, `$concat`, `$round`, etc.).
- `"$$REMOVE"` is used to delete a field inside a pipeline update.
- This feature makes complex updates much cleaner and more powerful.
- Always test pipeline updates carefully on a small set of documents first.

---

## 🔥 Bonus Challenge

Write an update pipeline that:

1. Calculates `finalPrice` after discount
2. Adds a field `isExpensive` (`true` if finalPrice > 20000)
3. Sets `stockStatus` to `"Critical"` if stock < 20, otherwise `"OK"`
```
