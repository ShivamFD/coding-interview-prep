# ⚛️ React: Toast Notification Component

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Toast%20Notification-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Toast notifications are small temporary messages that appear on the screen to give feedback to the user (success, error, warning, info).

Building a toast system is a very common interview task and appears in almost every real application.

In this problem we will create a simple but complete toast system using React.

---

## 🎯 Problem Statement

Create a Toast system that:

1. Can show different types of toasts: `success`, `error`, `info`, `warning`
2. Automatically disappears after a few seconds
3. Can be closed manually
4. Supports multiple toasts at the same time
5. Appears in the top-right corner

---

## 💻 Solution

```jsx
import { useState, useEffect } from "react";

// ============================================
// Toast Item Component
// ============================================
function Toast({ id, message, type, onClose }) {
  useEffect(() => {
    const timer = setTimeout(() => {
      onClose(id);
    }, 3000); // Auto close after 3 seconds

    return () => clearTimeout(timer);
  }, [id, onClose]);

  const backgroundColors = {
    success: "#4caf50",
    error: "#f44336",
    warning: "#ff9800",
    info: "#2196f3"
  };

  return (
    <div
      style={{
        backgroundColor: backgroundColors[type] || "#333",
        color: "white",
        padding: "12px 20px",
        borderRadius: "6px",
        marginBottom: "10px",
        minWidth: "250px",
        boxShadow: "0 4px 12px rgba(0,0,0,0.15)",
        display: "flex",
        justifyContent: "space-between",
        alignItems: "center",
        animation: "slideIn 0.3s ease"
      }}
    >
      <span>{message}</span>
      <button
        onClick={() => onClose(id)}
        style={{
          background: "transparent",
          border: "none",
          color: "white",
          fontSize: "18px",
          cursor: "pointer",
          marginLeft: "12px"
        }}
      >
        ×
      </button>
    </div>
  );
}

// ============================================
// Main App with Toast System
// ============================================
function App() {
  const [toasts, setToasts] = useState([]);

  const addToast = (message, type = "info") => {
    const id = Date.now() + Math.random();
    setToasts((prev) => [...prev, { id, message, type }]);
  };

  const removeToast = (id) => {
    setToasts((prev) => prev.filter((toast) => toast.id !== id));
  };

  return (
    <div style={{ fontFamily: "sans-serif", padding: "40px" }}>
      <h2>Toast Notification Demo</h2>

      <div style={{ display: "flex", gap: "10px", marginBottom: "30px", flexWrap: "wrap" }}>
        <button onClick={() => addToast("Data saved successfully!", "success")}>
          Show Success
        </button>
        <button onClick={() => addToast("Something went wrong!", "error")}>
          Show Error
        </button>
        <button onClick={() => addToast("Please check your input", "warning")}>
          Show Warning
        </button>
        <button onClick={() => addToast("New update available", "info")}>
          Show Info
        </button>
      </div>

      {/* Toast Container */}
      <div
        style={{
          position: "fixed",
          top: "20px",
          right: "20px",
          zIndex: 9999
        }}
      >
        {toasts.map((toast) => (
          <Toast
            key={toast.id}
            id={toast.id}
            message={toast.message}
            type={toast.type}
            onClose={removeToast}
          />
        ))}
      </div>

      {/* Simple animation */}
      <style>
        {`
          @keyframes slideIn {
            from {
              transform: translateX(100%);
              opacity: 0;
            }
            to {
              transform: translateX(0);
              opacity: 1;
            }
          }
        `}
      </style>
    </div>
  );
}

export default App;
```

---

## 🧠 Explanation

1. We keep an array of active toasts in state.
2. Each toast has a unique `id`, `message`, and `type`.
3. The `Toast` component automatically removes itself after 3 seconds using `useEffect`.
4. User can also close a toast manually by clicking the × button.
5. Multiple toasts can appear at the same time and stack vertically.

---

## 💡 Key Interview Points

- How would you create a global toast system using Context API?
- How can we prevent memory leaks with the timer?
- How would you add different positions (top-left, bottom-right, etc.)?
- Difference between toast and modal
- How would you support custom duration for each toast?

---

## 🔥 Bonus Challenges

1. Convert this into a reusable `useToast` custom hook + Context
2. Add progress bar showing remaining time
3. Support different positions via props
4. Add enter and exit animations using CSS classes
```
