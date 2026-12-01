# 🔐 Node.js + Express: Simple Authentication Middleware

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Auth%20Middleware-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Authentication middleware is used to protect certain routes so that only authorized users can access them.

In this problem we will create a **simple token-based authentication** system (without JWT libraries) to understand the core concept.

### How it works:
1. User logs in with username & password
2. Server returns a token
3. Client sends the token in the `Authorization` header
4. Middleware checks the token before allowing access to protected routes

---

## 🎯 Problem Statement

Create an Express server that has:

1. A login route that returns a token
2. A protected route that only works with a valid token
3. An authentication middleware that checks the token

---

## 💻 Solution

```js
const express = require("express");
const app = express();

app.use(express.json());

// ============================================
// Fake user database
// ============================================
const users = [
  { id: 1, username: "rahul", password: "123456" },
  { id: 2, username: "priya", password: "abcdef" }
];

// Store valid tokens (in real apps use JWT or Redis)
const validTokens = new Set();

// ============================================
// Authentication Middleware
// ============================================
const authenticate = (req, res, next) => {
  const authHeader = req.headers["authorization"];

  if (!authHeader) {
    return res.status(401).json({
      success: false,
      message: "Access denied. No token provided."
    });
  }

  // Expected format: "Bearer <token>"
  const token = authHeader.split(" ")[1];

  if (!token || !validTokens.has(token)) {
    return res.status(403).json({
      success: false,
      message: "Invalid or expired token."
    });
  }

  // Token is valid → continue
  next();
};

// ============================================
// Login Route
// ============================================
app.post("/login", (req, res) => {
  const { username, password } = req.body;

  const user = users.find(
    (u) => u.username === username && u.password === password
  );

  if (!user) {
    return res.status(401).json({
      success: false,
      message: "Invalid username or password"
    });
  }

  // Create a simple token
  const token = "token_" + user.id + "_" + Date.now();
  validTokens.add(token);

  res.json({
    success: true,
    message: "Login successful",
    token: token
  });
});

// ============================================
// Protected Route
// ============================================
app.get("/profile", authenticate, (req, res) => {
  res.json({
    success: true,
    message: "This is a protected profile route",
    data: {
      name: "Rahul Sharma",
      email: "rahul@example.com",
      role: "Developer"
    }
  });
});

// ============================================
// Public Route
// ============================================
app.get("/", (req, res) => {
  res.json({
    message: "Welcome to the API",
    endpoints: {
      "POST /login": "Login to get token",
      "GET /profile": "Protected route (requires token)"
    }
  });
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

### How to Test

**1. Login:**
```bash
curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"rahul","password":"123456"}'
```

**2. Access protected route:**
```bash
curl http://localhost:3000/profile \
  -H "Authorization: Bearer <your_token_here>"
```

---

## 🧠 Explanation

1. The `/login` route checks the username and password.
2. If correct, it creates a simple token and stores it in a `Set`.
3. The `authenticate` middleware:
   - Reads the `Authorization` header
   - Extracts the token
   - Checks if the token exists in `validTokens`
4. Only if the token is valid, `next()` is called and the protected route runs.

---

## 💡 Key Interview Points

- What is the difference between Authentication and Authorization?
- Why do we use middleware for authentication?
- What is the purpose of the `Authorization` header?
- Why is storing tokens in a `Set` not suitable for production?
- How does this pattern evolve into JWT authentication?

---

## 🔥 Bonus Challenges

1. Add a logout route that removes the token from `validTokens`
2. Make the token expire after 1 hour
3. Protect multiple routes using the same middleware
4. Add a simple role check (admin vs user)
```
