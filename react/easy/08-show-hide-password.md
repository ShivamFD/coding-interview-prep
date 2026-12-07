# ⚛️ React: Show / Hide Password Toggle

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Password%20Toggle-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

A very common UI pattern in login and signup forms is the ability to show or hide the password.

This problem helps you practice:
- Boolean state
- Controlled input
- Conditional rendering of input type
- Simple toggle logic

---

## 🎯 Problem Statement

Create a component that:

1. Has a password input field
2. Has a button (or icon) to toggle visibility
3. Changes the input type between `"password"` and `"text"`
4. Updates the button text based on the current state

---

## 💻 Solution

```jsx
import { useState } from "react";

function PasswordToggle() {
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);

  const handleToggle = () => {
    setShowPassword((prev) => !prev);
  };

  return (
    <div style={{ maxWidth: "350px", margin: "50px auto", fontFamily: "sans-serif" }}>
      <h2>Password Toggle</h2>

      <div style={{ position: "relative" }}>
        <input
          type={showPassword ? "text" : "password"}
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Enter password"
          style={{
            width: "100%",
            padding: "10px",
            paddingRight: "70px",
            fontSize: "16px",
            boxSizing: "border-box"
          }}
        />

        <button
          onClick={handleToggle}
          style={{
            position: "absolute",
            right: "5px",
            top: "50%",
            transform: "translateY(-50%)",
            border: "none",
            background: "transparent",
            cursor: "pointer",
            fontSize: "14px",
            color: "#2563eb"
          }}
        >
          {showPassword ? "Hide" : "Show"}
        </button>
      </div>

      <p style={{ marginTop: "10px", color: "#666" }}>
        Current value: {password || "(empty)"}
      </p>
    </div>
  );
}

export default PasswordToggle;
```

---

## 🧠 Explanation

- We use two states:
  - `password` → stores the input value
  - `showPassword` → controls whether the password is visible
- The `type` of the input is dynamically set using a ternary operator.
- Clicking the button toggles the boolean state.
- Using the functional update `setShowPassword(prev => !prev)` is the recommended way.

---

## 💡 Key Interview Points

- How do you toggle a boolean state?
- Difference between controlled and uncontrolled inputs
- Why should we use the functional form of `setState`?
- How would you improve accessibility (ARIA attributes)?

---

## 🔥 Bonus Challenges

1. Add a real eye icon instead of text (you can use emoji 👁️)
2. Disable the toggle button when the input is empty
3. Create a reusable `PasswordInput` component
```
