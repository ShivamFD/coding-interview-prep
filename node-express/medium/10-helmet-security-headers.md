# 🛡️ Node.js + Express: Helmet & Security Headers

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Helmet%20%26%20Security-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Security is a critical part of any backend application.

**Helmet** is a popular Express middleware that helps secure your app by setting important HTTP response headers automatically.

These headers protect against common attacks such as:
- Cross-Site Scripting (XSS)
- Clickjacking
- MIME type sniffing
- And many others

---

## 🎯 Problem Statement

Create an Express server that:

1. Uses Helmet to set secure HTTP headers
2. Demonstrates some important individual headers
3. Shows how to customize Helmet configuration
4. Explains what each major header does

---

## 💻 Solution

```js
const express = require("express");
const helmet = require("helmet");

const app = express();

// ============================================
// 1. Basic Helmet Usage (Recommended)
// ============================================
app.use(helmet());

// ============================================
// 2. Custom Helmet Configuration (Optional)
// ============================================
/*
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'", "https://trusted.cdn.com"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        imgSrc: ["'self'", "data:", "https://images.example.com"]
      }
    },
    referrerPolicy: { policy: "no-referrer" },
    frameguard: { action: "deny" } // Prevent clickjacking
  })
);
*/

// ============================================
// Routes
// ============================================
app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "Server is running with Helmet security headers"
  });
});

app.get("/headers", (req, res) => {
  res.json({
    success: true,
    message: "Check the response headers in DevTools or Postman",
    tip: "Look for headers like Content-Security-Policy, X-Frame-Options, etc."
  });
});

// ============================================
// Start Server
// ============================================
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
  console.log("Open DevTools → Network → Response Headers to see Helmet headers");
});
```

---

## 📦 Install Helmet

```bash
npm install helmet
```

---

## 🔍 Important Headers Set by Helmet

| Header                        | Purpose                                              |
|-------------------------------|------------------------------------------------------|
| `Content-Security-Policy`     | Prevents XSS attacks by controlling resource loading |
| `X-Frame-Options` / `frameguard` | Protects against clickjacking                     |
| `X-Content-Type-Options`      | Prevents MIME-type sniffing                          |
| `Strict-Transport-Security`   | Forces HTTPS (HSTS)                                  |
| `Referrer-Policy`             | Controls how much referrer info is sent              |
| `X-DNS-Prefetch-Control`      | Controls browser DNS prefetching                     |
| `X-Download-Options`          | Prevents IE from executing downloads                 |

---

## 🧠 Explanation

1. Just calling `app.use(helmet())` enables a good set of default security headers.
2. You can customize individual middlewares if needed.
3. Always place Helmet early in the middleware stack.
4. Helmet does **not** protect against all attacks (you still need proper validation, authentication, etc.).

---

## 💡 Key Interview Points

- What is Helmet and why should we use it?
- What is Content Security Policy (CSP)?
- What is clickjacking and how does `X-Frame-Options` help?
- Difference between `helmet()` and configuring headers manually
- Is Helmet enough for complete security? (No)

---

## 🔥 Bonus Challenges

1. Customize the Content Security Policy for a frontend app
2. Disable a specific Helmet middleware (example: `helmet.xssFilter()`)
3. Compare response headers before and after adding Helmet
4. Add Helmet + CORS + Rate Limiting together in one project
```
