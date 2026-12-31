# 🔍 MongoDB: Basic $regex (Pattern Matching)

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-%24regex-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`$regex` is used to perform pattern matching on string fields in MongoDB (similar to `LIKE` in SQL).

It is very useful for:
- Search functionality
- Filtering names, emails, products, etc.
- Case-insensitive searches

---

## 🗄️ Sample Collection: `users`

```json
[
  { "_id": 1, "name": "Rahul Sharma", "email": "rahul@gmail.com", "city": "Delhi" },
  { "_id": 2, "name": "Priya Patel", "email": "priya@yahoo.com", "city": "Mumbai" },
  { "_id": 3, "name": "Amit Kumar", "email": "amit.kumar@gmail.com", "city": "Delhi" },
  { "_id": 4, "name": "Sneha Verma", "email": "sneha@outlook.com", "city": "Bangalore" },
  { "_id": 5, "name": "Vikram Singh", "email": "vikram@gmail.com", "city": "Pune" },
  { "_id": 6, "name": "Neha Gupta", "email": "neha123@yahoo.com", "city": "Mumbai" },
  { "_id": 7, "name": "Karan Mehta", "email": "karan@company.in", "city": "Delhi" },
  { "_id": 8, "name": "Anjali Rao", "email": "anjali.rao@gmail.com", "city": "Hyderabad" }
]
```

---

## 🎯 Tasks & Solutions

### 🔹 Task 1: Find users whose name starts with "A"

```js
db.users.find({ name: { $regex: /^A/ } })
```

---

### 🔹 Task 2: Find users whose name ends with "a"

```js
db.users.find({ name: { $regex: /a$/ } })
```

---

### 🔹 Task 3: Find users whose name contains "ra" (case-insensitive)

```js
db.users.find({ name: { $regex: /ra/i } })
```

---

### 🔹 Task 4: Find users with Gmail email addresses

```js
db.users.find({ email: { $regex: /@gmail\.com$/ } })
```

---

### 🔹 Task 5: Find users whose city starts with "M" or "D"

```js
db.users.find({ city: { $regex: /^(M|D)/ } })
```

---

### 🔹 Task 6: Find users whose name has exactly 10 characters (including space)

```js
db.users.find({ name: { $regex: /^.{10}$/ } })
```

---

### 🔹 Task 7: Using `$options` instead of inline flags

```js
db.users.find({
  name: { $regex: "rahul", $options: "i" }
})
```

---

## 💡 Key Takeaways

| Pattern       | Meaning                          |
|---------------|----------------------------------|
| `/^abc/`      | Starts with "abc"                |
| `/abc$/`      | Ends with "abc"                  |
| `/abc/`       | Contains "abc"                   |
| `/abc/i`      | Case-insensitive match           |
| `/^.{5}$/`    | Exactly 5 characters             |
| `/(A\|B)/`    | Starts with A or B               |

- Always escape special characters like `.` → `\.`
- Prefer `$options: "i"` when you want case-insensitive search
- `$regex` can be slower on large collections → consider text indexes for heavy search

---

## 🔥 Bonus Challenge

Write queries for the following:

1. Find users whose email ends with `.com`
2. Find users whose name contains "Kumar" or "Singh" (case-insensitive)
3. Find users whose city starts with a vowel (A, E, I, O, U)
```
