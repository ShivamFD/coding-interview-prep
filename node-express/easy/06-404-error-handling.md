# 🚫 Node.js + Express: Basic 404 Handler & Error Responses

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-404%20%26%20Error%20Handling-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

In every real Express application we need to handle:

1. Routes that do not exist → **404 Not Found**
2. Proper error responses with correct status codes

This is a fundamental concept every backend developer should know.

---

## 🎯 Problem Statement

Create an Express server that:

1. Has a few normal routes
2. Returns a proper **404** response when a route is not found
3. Returns meaningful error messages with correct status codes
4. Has a simple centralized error response format

---

## 💻 Solution

```js
const express = require("express");
const app = express();

app.use(express.json());

// ============================================
// Normal Routes
// ============================================

app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "Welcome to the API"
  });
});

app.get("/users", (req, res) => {
  res.json({
    success: true,
    data: [
      { id: 1, name: "Rahul" },
      { id: 2, name: "Priya" }
    ]
  });
});

app.get("/users/:id", (req, res) => {
  const userId = parseInt(req.params.id);

  if (isNaN(userId)) {
    return res.status(400).json({
      success: false,
      message: "Invalid user ID"
    });
  }

  if (userId > 2) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  res.json({
    success: true,
    data: { id: userId, name: userId === 1 ? "Rahul" : "Priya" }
  });
});

// ============================================
// 404 Handler (must be after all routes)
// ============================================
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: `Route ${req.method} ${req.url} not found`
  });
});

// ============================================
// Start Server
// ============================================
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

## 🧠 Explanation

- The **404 handler** is a middleware without a path. It runs only when no previous route matches.
- It must be placed **after** all other routes.
- We always send a consistent response format: `{ success, message }`.
- Common status codes used:
  - `200` → Success
  - `400` → Bad Request (invalid input)
  - `404` → Not Found
  - `500` → Internal Server Error

---

## 💡 Key Interview Points

- Why must the 404 handler be placed at the end?
- Difference between `res.status(404).json()` and `res.json()` + status
- What is the purpose of a consistent error response format?
- How would you handle unexpected server errors (try/catch or error middleware)?

---

## 🔥 Bonus Challenges

1. Add a POST `/users` route that returns 400 if name is missing
2. Create a simple error-handling middleware with 4 parameters `(err, req, res, next)`
3. Return different messages for API routes vs browser requests
```
