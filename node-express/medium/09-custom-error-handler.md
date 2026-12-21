# 🛡️ Node.js + Express: Custom Error Class & Centralized Error Handler

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Custom%20Error%20Handler-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

In professional Express applications, we don’t just send random error messages.

We create:
1. A **Custom Error Class** that contains status code + message
2. A **Centralized Error Handling Middleware** that catches all errors
3. Clean and consistent error responses

This is a very common pattern in real-world backend projects.

---

## 🎯 Problem Statement

Create an Express server that has:

1. A custom `AppError` class
2. Routes that throw different types of errors
3. A centralized error handling middleware
4. Consistent JSON error responses

---

## 💻 Solution

```js
const express = require("express");
const app = express();

app.use(express.json());

// ============================================
// 1. Custom Error Class
// ============================================
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith("4") ? "fail" : "error";
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}

// ============================================
// 2. Async Handler (to avoid try/catch everywhere)
// ============================================
const asyncHandler = (fn) => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
};

// ============================================
// 3. Routes
// ============================================

// Home route
app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "API is running"
  });
});

// Example: Not Found Error
app.get("/users/:id", asyncHandler(async (req, res, next) => {
  const userId = parseInt(req.params.id);

  if (userId > 10) {
    return next(new AppError("User not found", 404));
  }

  res.json({
    success: true,
    data: { id: userId, name: "Rahul" }
  });
}));

// Example: Validation Error
app.post("/register", asyncHandler(async (req, res, next) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return next(new AppError("Name and email are required", 400));
  }

  res.status(201).json({
    success: true,
    message: "User registered successfully"
  });
}));

// Example: Server Error
app.get("/error", asyncHandler(async (req, res, next) => {
  throw new Error("Something went wrong on the server");
}));

// ============================================
// 4. 404 Handler
// ============================================
app.use((req, res, next) => {
  next(new AppError(`Route ${req.originalUrl} not found`, 404));
});

// ============================================
// 5. Centralized Error Handling Middleware
// ============================================
app.use((err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || "error";

  res.status(err.statusCode).json({
    success: false,
    status: err.status,
    message: err.message,
    // Only show stack in development
    ...(process.env.NODE_ENV === "development" && { stack: err.stack })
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

1. **AppError Class**  
   - Extends the built-in `Error`
   - Adds `statusCode` and `status`
   - Marks operational errors with `isOperational`

2. **asyncHandler**  
   - Wraps async functions so we don’t need try/catch in every route
   - Automatically passes errors to the error middleware

3. **Centralized Error Middleware**  
   - Has 4 parameters: `(err, req, res, next)`
   - Sends a consistent JSON response
   - Defaults to 500 if no status code is set

---

## 💡 Key Interview Points

- Why do we create a custom error class?
- What is the difference between operational errors and programming errors?
- Why does the error middleware have 4 parameters?
- How does `asyncHandler` work internally?
- Why should we not leak stack traces in production?

---

## 🔥 Bonus Challenges

1. Add different error messages for development and production
2. Handle MongoDB duplicate key errors (code 11000)
3. Create more specific error classes (`ValidationError`, `AuthError`, etc.)
4. Add a logger that records all errors
```
