# ⚛️ React: Error Boundary

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Error%20Boundary-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

In React, an error in one component can break the entire UI.

An **Error Boundary** is a special React component that catches JavaScript errors anywhere in its child component tree, logs them, and displays a fallback UI instead of crashing the whole application.

### Important Notes:
- Error Boundaries only catch errors in **class components** (for now)
- They do **not** catch errors in:
  - Event handlers
  - Asynchronous code (`setTimeout`, promises)
  - Server-side rendering
  - Errors thrown in the error boundary itself

---

## 🎯 Problem Statement

Create an Error Boundary component that:

1. Catches errors in its children
2. Displays a fallback UI when an error occurs
3. Shows the error message
4. Provides a “Try Again” button to reset the error state
5. Demonstrate it with a component that throws an error

---

## 💻 Solution

```jsx
import { Component, useState } from "react";

// ============================================
// Error Boundary (Class Component)
// ============================================
class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = {
      hasError: false,
      error: null
    };
  }

  // Update state so the next render shows the fallback UI
  static getDerivedStateFromError(error) {
    return {
      hasError: true,
      error: error
    };
  }

  // Log the error (you can send it to an error reporting service)
  componentDidCatch(error, errorInfo) {
    console.error("Error caught by Error Boundary:", error);
    console.error("Error Info:", errorInfo);
  }

  handleReset = () => {
    this.setState({
      hasError: false,
      error: null
    });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div style={{
          padding: "30px",
          margin: "40px auto",
          maxWidth: "500px",
          border: "2px solid #ff4d4d",
          borderRadius: "8px",
          backgroundColor: "#fff5f5",
          textAlign: "center",
          fontFamily: "sans-serif"
        }}>
          <h2 style={{ color: "#ff4d4d" }}>Something went wrong</h2>
          <p style={{ color: "#666" }}>
            {this.state.error && this.state.error.toString()}
          </p>
          <button
            onClick={this.handleReset}
            style={{
              padding: "10px 20px",
              backgroundColor: "#ff4d4d",
              color: "white",
              border: "none",
              borderRadius: "5px",
              cursor: "pointer",
              fontSize: "16px"
            }}
          >
            Try Again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// ============================================
// Component that can throw an error
// ============================================
function BuggyComponent() {
  const [count, setCount] = useState(0);

  if (count === 3) {
    throw new Error("I crashed when count reached 3!");
  }

  return (
    <div style={{ textAlign: "center", marginTop: "40px", fontFamily: "sans-serif" }}>
      <h2>Buggy Counter</h2>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
      <p style={{ color: "#888", marginTop: "10px" }}>
        (App will crash when count reaches 3)
      </p>
    </div>
  );
}

// ============================================
// App Component
// ============================================
function App() {
  return (
    <div>
      <h1 style={{ textAlign: "center" }}>Error Boundary Demo</h1>

      <ErrorBoundary>
        <BuggyComponent />
      </ErrorBoundary>
    </div>
  );
}

export default App;
```

---

## 🧠 Explanation

### Two important lifecycle methods:

1. **`static getDerivedStateFromError(error)`**
   - Used to update state so the next render shows the fallback UI.
   - Must be pure (no side effects).

2. **`componentDidCatch(error, errorInfo)`**
   - Used for side effects like logging the error.
   - Receives the error and component stack information.

### How it works:
- When a child component throws an error, React looks for the nearest Error Boundary.
- The Error Boundary updates its state and renders the fallback UI.
- The rest of the application continues to work normally.

---

## 💡 Key Interview Points

- Why do Error Boundaries have to be class components?
- What kind of errors do Error Boundaries **not** catch?
- Difference between `getDerivedStateFromError` and `componentDidCatch`
- How would you report errors to a service like Sentry?
- Can we have multiple Error Boundaries in one app? (Yes – recommended)

---

## 🔥 Bonus Challenges

1. Create a reusable Error Boundary that accepts a custom fallback component as a prop
2. Add an error boundary around individual sections of a page (so one crash doesn’t break everything)
3. Log the error to `console` in a structured way
4. Research how React 19 is improving error handling
```
