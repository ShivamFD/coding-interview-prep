# 🔍 MongoDB: $exists and Null Checks

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-%24exists%20%26%20Null-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

In real-world data, some fields may be missing or set to `null`.

MongoDB provides useful operators to handle these cases:

| Operator / Check        | Purpose                                      |
|-------------------------|----------------------------------------------|
| `$exists: true`         | Field is present in the document             |
| `$exists: false`        | Field is **not** present                     |
| `{ field: null }`       | Field is either `null` or does not exist     |
| `{ field: { $eq: null } }` | Same as above                             |
| `{ field: { $ne: null } }` | Field exists and is not null              |

---

## 🗄️ Sample Collection: `users`

```json
[
  { "_id": 1, "name": "Rahul", "email": "rahul@example.com", "age": 28, "city": "Delhi" },
  { "_id": 2, "name": "Priya", "email": "priya@example.com", "age": 25 },
  { "_id": 3, "name": "Amit", "email": null, "age": 32, "city": "Mumbai" },
  { "_id": 4, "name": "Sneha", "age": 27, "city": "Bangalore" },
  { "_id": 5, "name": "Vikram", "email": "vikram@example.com", "city": "Delhi" },
  { "_id": 6, "name": "Neha", "email": "neha@example.com", "age": null, "city": "Pune" }
]
```

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Find users who have the `city` field

```js
db.users.find({ city: { $exists: true } })
```

---

### 🔹 Task 2: Find users who do **not** have the `email` field

```js
db.users.find({ email: { $exists: false } })
```

---

### 🔹 Task 3: Find users where `email` is null or missing

```js
db.users.find({ email: null })
```

---

### 🔹 Task 4: Find users who have an email (exists and is not null)

```js
db.users.find({ email: { $ne: null } })
```

---

### 🔹 Task 5: Find users who have the `age` field and age is greater than 30

```js
db.users.find({
  age: { $exists: true, $gt: 30 }
})
```

---

### 🔹 Task 6: Find users missing the `age` field

```js
db.users.find({ age: { $exists: false } })
```

---

### 🔹 Task 7: Practical Example – Users with incomplete profiles

```js
// Users who don't have either email or city
db.users.find({
  $or: [
    { email: { $exists: false } },
    { city: { $exists: false } },
    { email: null }
  ]
})
```

---

## 💡 Key Takeaways

- `$exists: true` → field is present (even if value is `null`)
- `$exists: false` → field is completely missing
- `{ field: null }` matches both missing fields and fields with value `null`
- Use `$ne: null` when you want the field to exist **and** have a real value
- These checks are very common when cleaning data or handling optional fields

---

## 🔥 Bonus Challenge

Write queries for the following:

1. Find users who have both `email` and `city` fields
2. Find users whose `age` is either missing or `null`
3. Count how many users do not have an email address
```
