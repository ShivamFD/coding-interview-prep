# ⚛️ React: Modal Component

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Modal%20Component-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

A Modal (or Dialog) is a common UI pattern used to show important content on top of the current page.

This problem helps you practice:
- Conditional rendering
- Managing open/close state
- Handling background click (overlay)
- Basic accessibility ideas
- Creating a reusable component

---

## 🎯 Problem Statement

Create a `Modal` component that:

1. Can be opened and closed
2. Shows a dark overlay behind the content
3. Closes when the user clicks the overlay or the close button
4. Prevents the background from scrolling when open (basic version)
5. Accepts content through `children`

---

## 💻 Solution

```jsx
import { useState, useEffect } from "react";

function Modal({ isOpen, onClose, title, children }) {
  // Prevent background scrolling when modal is open
  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = "hidden";
    } else {
      document.body.style.overflow = "auto";
    }

    // Cleanup
    return () => {
      document.body.style.overflow = "auto";
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div
      onClick={onClose}
      style={{
        position: "fixed",
        top: 0,
        left: 0,
        width: "100%",
        height: "100%",
        backgroundColor: "rgba(0, 0, 0, 0.5)",
        display: "flex",
        justifyContent: "center",
        alignItems: "center",
        zIndex: 1000
      }}
    >
      {/* Modal Content */}
      <div
        onClick={(e) => e.stopPropagation()} // Prevent closing when clicking inside
        style={{
          backgroundColor: "white",
          padding: "24px",
          borderRadius: "8px",
          width: "90%",
          maxWidth: "500px",
          boxShadow: "0 10px 25px rgba(0,0,0,0.2)",
          position: "relative"
        }}
      >
        {/* Header */}
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: "16px" }}>
          <h2 style={{ margin: 0 }}>{title}</h2>
          <button
            onClick={onClose}
            style={{
              border: "none",
              background: "transparent",
              fontSize: "24px",
              cursor: "pointer",
              lineHeight: 1
            }}
          >
            ×
          </button>
        </div>

        {/* Body */}
        <div>{children}</div>
      </div>
    </div>
  );
}

// ============================================
// Usage Example
// ============================================
function App() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div style={{ padding: "40px", fontFamily: "sans-serif" }}>
      <h1>Modal Example</h1>
      <button
        onClick={() => setIsModalOpen(true)}
        style={{
          padding: "10px 20px",
          fontSize: "16px",
          cursor: "pointer"
        }}
      >
        Open Modal
      </button>

      <Modal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        title="Welcome"
      >
        <p>This is a reusable modal component.</p>
        <p>You can put any content here.</p>
        <button onClick={() => setIsModalOpen(false)}>
          Close
        </button>
      </Modal>
    </div>
  );
}

export default App;
```

---

## 🧠 Explanation

1. The modal is controlled by the `isOpen` prop.
2. Clicking the dark overlay calls `onClose`.
3. `e.stopPropagation()` prevents the modal from closing when clicking inside the content.
4. We use `useEffect` to disable background scrolling when the modal is open.
5. The component is reusable — just pass `isOpen`, `onClose`, `title`, and `children`.

---

## 💡 Key Interview Points

- How do you make a modal accessible (focus trap, ESC key)?
- Difference between controlled and uncontrolled modal
- Why do we use `e.stopPropagation()`?
- How would you add animation (fade-in / scale)?
- How would you handle multiple modals?

---

## 🔥 Bonus Challenges

1. Close the modal when the user presses the `Escape` key
2. Add a fade-in animation using CSS
3. Create a confirmation modal (Yes / No buttons)
4. Prevent the modal from closing when clicking the overlay (optional prop)
```
