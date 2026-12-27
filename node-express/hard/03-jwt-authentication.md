# 🔐 Node.js + Express: JWT Authentication

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-JWT%20Authentication-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

JWT (JSON Web Token) is the most popular way to implement authentication in modern APIs.

### Flow:
1. User logs in with email & password
2. Server verifies credentials and creates a JWT
3. Client stores the token and sends it in the `Authorization` header
4. Protected routes verify the token before allowing access

In this problem we will implement a complete (simplified) JWT authentication system.

---

## 🎯 Problem Statement

Create an Express server that supports:

1. User registration (in-memory for simplicity)
2. User login → returns a JWT
3. Protected route that only works with a valid token
4. Middleware to verify JWT
5. Proper error handling

> **Note:** We are using an in-memory array instead of a database for simplicity. In real projects you would use MongoDB/PostgreSQL + bcrypt.

---

## 💻 Solution

```js
const express = require("express");
const jwt = require("jsonwebtoken");
const bcrypt = require("bcryptjs");

const app = express();
app.use(express.json());

// ============================================
// Configuration
// ============================================
const JWT_SECRET = "mySuperSecretKey123"; // In real apps use process.env.JWT_SECRET
const users = []; // In-memory storage

// ============================================
// Middleware: Verify JWT
// ============================================
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers["authorization"];
  const token = authHeader && authHeader.split(" ")[1]; // Bearer <token>

  if (!token) {
    return res.status(401).json({
      success: false,
      message: "Access denied. No token provided."
    });
  }

  try {
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = decoded; // Attach user payload to request
    next();
  } catch (error) {
    return res.status(403).json({
      success: false,
      message: "Invalid or expired token."
    });
  }
};

// ============================================
// Routes
// ============================================

// 1. Register
app.post("/register", async (req, res) => {
  try {
    const { name, email, password } = req.body;

    if (!name || !email || !password) {
      return res.status(400).json({
        success: false,
        message: "Name, email and password are required"
      });
    }

    // Check if user already exists
    const existingUser = users.find((u) => u.email === email);
    if (existingUser) {
      return res.status(400).json({
        success: false,
        message: "User already exists"
      });
    }

    // Hash password
    const hashedPassword = await bcrypt.hash(password, 10);

    const newUser = {
      id: users.length + 1,
      name,
      email,
      password: hashedPassword
    };

    users.push(newUser);

    res.status(201).json({
      success: true,
      message: "User registered successfully",
      user: { id: newUser.id, name: newUser.name, email: newUser.email }
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong"
    });
  }
});

// 2. Login
app.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({
        success: false,
        message: "Email and password are required"
      });
    }

    const user = users.find((u) => u.email === email);
    if (!user) {
      return res.status(401).json({
        success: false,
        message: "Invalid email or password"
      });
    }

    // Compare password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(401).json({
        success: false,
        message: "Invalid email or password"
      });
    }

    // Create JWT
    const token = jwt.sign(
      { id: user.id, email: user.email, name: user.name },
      JWT_SECRET,
      { expiresIn: "1h" }
    );

    res.json({
      success: true,
      message: "Login successful",
      token,
      user: { id: user.id, name: user.name, email: user.email }
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong"
    });
  }
});

// 3. Protected Route
app.get("/profile", authenticateToken, (req, res) => {
  res.json({
    success: true,
    message: "Welcome to your profile",
    user: req.user
  });
});

// 4. Public Route
app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "Welcome to the API. Use /register and /login"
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

## 📦 Required Packages

```bash
npm install express jsonwebtoken bcryptjs
```

---

## 🧪 How to Test

### 1. Register a user
```http
POST /register
Content-Type: application/json

{
  "name": "Rahul",
  "email": "rahul@example.com",
  "password": "secret123"
}
```

### 2. Login
```http
POST /login
Content-Type: application/json

{
  "email": "rahul@example.com",
  "password": "secret123"
}
```

Copy the `token` from the response.

### 3. Access protected route
```http
GET /profile
Authorization: Bearer <your_token_here>
```

---

## 🧠 Explanation

1. **Registration**: Password is hashed using `bcrypt` before storing.
2. **Login**: Password is compared using `bcrypt.compare`. On success we create a JWT.
3. **JWT Payload**: Contains `id`, `email`, and `name`.
4. **authenticateToken middleware**:
   - Extracts token from `Authorization: Bearer <token>`
   - Verifies it using `jwt.verify`
   - Attaches the decoded payload to `req.user`
5. Protected routes use the middleware before the route handler.

---

## 💡 Key Interview Points

- What is the structure of a JWT? (Header.Payload.Signature)
- Difference between JWT and Session-based authentication
- Why do we hash passwords? Why not store them in plain text?
- What is the purpose of `expiresIn`?
- Where should the client store the JWT? (memory / httpOnly cookie / localStorage)
- How would you implement refresh tokens?
- Common security issues with JWTs

---

## 🔥 Bonus Challenges

1. Add a `/logout` concept using token blacklisting (in-memory)
2. Implement role-based access (`admin` vs `user`)
3. Move JWT_SECRET and port to environment variables using `dotenv`
4. Add input validation using Joi or Zod
5. Replace in-memory storage with MongoDB
```
