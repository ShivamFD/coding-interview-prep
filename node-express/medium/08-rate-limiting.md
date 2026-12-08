# ⏱️ Node.js + Express: Simple Rate Limiting Middleware

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Rate%20Limiting-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Rate limiting is used to control how many requests a client can make in a given time period.

### Why is it important?
- Prevents abuse and brute-force attacks
- Protects server resources
- Improves stability under high traffic

In this problem we will build a **simple in-memory rate limiter**.

---

## 🎯 Problem Statement

Create a rate limiting middleware that:

1. Allows only **5 requests per minute** per IP address
2. Returns status `429 Too Many Requests` when the limit is exceeded
3. Shows remaining requests in the response headers
4. Works with any route

---

## 💻 Solution

```js
const express = require("express");
const app = express();

app.use(express.json());

// ============================================
// Simple In-Memory Rate Limiter
// ============================================
const rateLimitMap = new Map();

const rateLimiter = (req, res, next) => {
  const ip = req.ip || req.connection.remoteAddress;
  const now = Date.now();
  const windowMs = 60 * 1000; // 1 minute
  const maxRequests = 5;

  if (!rateLimitMap.has(ip)) {
    rateLimitMap.set(ip, []);
  }

  const timestamps = rateLimitMap.get(ip);

  // Remove old timestamps that are outside the time window
  const updatedTimestamps = timestamps.filter(
    (timestamp) => now - timestamp < windowMs
  );

  if (updatedTimestamps.length >= maxRequests) {
    return res.status(429).json({
      success: false,
      message: "Too many requests. Please try again later."
    });
  }

  // Add current request timestamp
  updatedTimestamps.push(now);
  rateLimitMap.set(ip, updatedTimestamps);

  // Optional: send remaining requests info
  res.setHeader("X-RateLimit-Limit", maxRequests);
  res.setHeader("X-RateLimit-Remaining", maxRequests - updatedTimestamps.length);

  next();
};

// Apply rate limiter globally
app.use(rateLimiter);

// ============================================
// Routes
// ============================================
app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "Welcome! This route is rate limited."
  });
});

app.get("/api/data", (req, res) => {
  res.json({
    success: true,
    data: ["item1", "item2", "item3"]
  });
});

app.post("/login", (req, res) => {
  res.json({
    success: true,
    message: "Login attempt recorded"
  });
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

## 🧠 Explanation

1. We use a `Map` to store request timestamps for each IP.
2. On every request we:
   - Remove timestamps older than 1 minute
   - Check if the number of remaining timestamps has reached the limit
3. If the limit is exceeded → return `429`.
4. Otherwise we record the current timestamp and call `next()`.
5. We also send helpful headers: `X-RateLimit-Limit` and `X-RateLimit-Remaining`.

---

## 💡 Key Interview Points

- Why do we need rate limiting?
- Difference between in-memory and distributed rate limiting (Redis)
- What is HTTP status code 429?
- How would you implement different limits for different routes?
- Limitations of an in-memory solution (doesn’t work well with multiple servers)

---

## 🔥 Bonus Challenges

1. Make the limit and time window configurable
2. Apply different limits for `/login` (stricter) and other routes
3. Add a `Retry-After` header when the limit is exceeded
4. Clean up old IPs from the Map periodically
```
