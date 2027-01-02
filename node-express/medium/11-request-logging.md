# 📋 Node.js + Express: Custom Request Logging Middleware

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Request%20Logging-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Logging every incoming request is extremely important in real applications for:

- Debugging
- Monitoring performance
- Tracking errors
- Understanding user behavior

In this problem we will build a **custom request logging middleware** that logs:
- HTTP Method
- URL
- Status Code
- Response Time
- Timestamp

---

## 🎯 Problem Statement

Create a custom logging middleware that:

1. Logs every incoming request
2. Shows the time taken to process the request
3. Logs the final status code
4. Works for all routes
5. Has a clean and readable format

---

## 💻 Solution

```js
const express = require("express");
const app = express();

app.use(express.json());

// ============================================
// Custom Request Logger Middleware
// ============================================
const requestLogger = (req, res, next) => {
  const start = Date.now();
  const timestamp = new Date().toISOString();

  // Log when the response is finished
  res.on("finish", () => {
    const duration = Date.now() - start;
    const { method, originalUrl } = req;
    const { statusCode } = res;

    // Color codes for terminal (optional)
    const statusColor =
      statusCode >= 500 ? "\x1b[31m" : // Red
      statusCode >= 400 ? "\x1b[33m" : // Yellow
      statusCode >= 300 ? "\x1b[36m" : // Cyan
      statusCode >= 200 ? "\x1b[32m" : // Green
      "\x1b[0m";

    console.log(
      `[${timestamp}] ${method} ${originalUrl} ${statusColor}${statusCode}\x1b[0m - ${duration}ms`
    );
  });

  next();
};

// Apply the logger globally
app.use(requestLogger);

// ============================================
// Routes
// ============================================
app.get("/", (req, res) => {
  res.json({ message: "Welcome to the API" });
});

app.get("/users", (req, res) => {
  res.json([
    { id: 1, name: "Rahul" },
    { id: 2, name: "Priya" }
  ]);
});

app.get("/slow", (req, res) => {
  // Simulate a slow request
  setTimeout(() => {
    res.json({ message: "This was a slow response" });
  }, 1200);
});

app.get("/error", (req, res) => {
  res.status(500).json({ message: "Internal Server Error" });
});

app.post("/login", (req, res) => {
  res.status(201).json({ message: "Login successful" });
});

// 404 handler
app.use((req, res) => {
  res.status(404).json({ message: "Route not found" });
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

1. We record the start time when the request enters the middleware.
2. We listen to the `finish` event on the response object. This event fires when the response has been sent.
3. We calculate the duration and log useful information.
4. Colored status codes make logs easier to read in the terminal.
5. The middleware is applied globally using `app.use(requestLogger)`.

---

## 💡 Key Interview Points

- Why should we use `res.on("finish")` instead of logging before `next()`?
- Difference between custom logger and libraries like `morgan`
- What information is most important to log in production?
- How would you log request body safely (without logging passwords)?
- How can we write logs to a file instead of console?

---

## 🔥 Bonus Challenges

1. Add the client IP address to the log
2. Skip logging for specific routes (example: `/health`)
3. Write logs into a file using the `fs` module
4. Create different log formats (dev vs production)
5. Integrate the popular `morgan` package and compare it with your custom logger
```
