# ⚛️ React: Custom Dropdown Component

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Custom%20Dropdown-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

A custom dropdown is a very common UI component in interviews and real projects.

Building it yourself helps you practice:
- Controlled state
- Conditional rendering
- Event handling (click outside)
- Keyboard accessibility basics
- Component composition

---

## 🎯 Problem Statement

Create a reusable Dropdown component that:

1. Shows a list of options
2. Allows selecting one option
3. Closes when an option is selected
4. Closes when clicking outside
5. Displays the currently selected value

---

## 💻 Solution

```jsx
import { useState, useEffect, useRef } from "react";

const options = [
  { id: 1, label: "React" },
  { id: 2, label: "JavaScript" },
  { id: 3, label: "Node.js" },
  { id: 4, label: "MongoDB" },
  { id: 5, label: "TypeScript" },
  { id: 6, label: "PostgreSQL" }
];

function CustomDropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const [selected, setSelected] = useState(null);
  const dropdownRef = useRef(null);

  // Close dropdown when clicking outside
  useEffect(() => {
    function handleClickOutside(event) {
      if (dropdownRef.current && !dropdownRef.current.contains(event.target)) {
        setIsOpen(false);
      }
    }

    document.addEventListener("mousedown", handleClickOutside);

    return () => {
      document.removeEventListener("mousedown", handleClickOutside);
    };
  }, []);

  const handleSelect = (option) => {
    setSelected(option);
    setIsOpen(false);
  };

  return (
    <div style={{ maxWidth: "300px", margin: "40px auto", fontFamily: "sans-serif" }}>
      <h2>Custom Dropdown</h2>

      <div ref={dropdownRef} style={{ position: "relative" }}>
        {/* Selected Value / Toggle Button */}
        <button
          onClick={() => setIsOpen(!isOpen)}
          style={{
            width: "100%",
            padding: "12px 16px",
            fontSize: "16px",
            textAlign: "left",
            backgroundColor: "#fff",
            border: "1px solid #ccc",
            borderRadius: "6px",
            cursor: "pointer",
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center"
          }}
        >
          <span>{selected ? selected.label : "Select a technology"}</span>
          <span>{isOpen ? "▲" : "▼"}</span>
        </button>

        {/* Options List */}
        {isOpen && (
          <ul
            style={{
              position: "absolute",
              top: "100%",
              left: 0,
              right: 0,
              margin: 0,
              padding: 0,
              listStyle: "none",
              border: "1px solid #ccc",
              borderRadius: "6px",
              backgroundColor: "#fff",
              boxShadow: "0 4px 12px rgba(0,0,0,0.1)",
              zIndex: 10,
              maxHeight: "220px",
              overflowY: "auto"
            }}
          >
            {options.map((option) => (
              <li
                key={option.id}
                onClick={() => handleSelect(option)}
                style={{
                  padding: "12px 16px",
                  cursor: "pointer",
                  backgroundColor:
                    selected?.id === option.id ? "#e6f7ff" : "transparent"
                }}
                onMouseEnter={(e) => {
                  if (selected?.id !== option.id) {
                    e.currentTarget.style.backgroundColor = "#f5f5f5";
                  }
                }}
                onMouseLeave={(e) => {
                  if (selected?.id !== option.id) {
                    e.currentTarget.style.backgroundColor = "transparent";
                  }
                }}
              >
                {option.label}
              </li>
            ))}
          </ul>
        )}
      </div>

      {selected && (
        <p style={{ marginTop: "16px", color: "#555" }}>
          You selected: <strong>{selected.label}</strong>
        </p>
      )}
    </div>
  );
}

export default CustomDropdown;
```

---

## 🧠 Explanation

1. `isOpen` controls whether the dropdown list is visible.
2. `selected` stores the currently chosen option.
3. `useRef` + `useEffect` is used to detect clicks outside the dropdown and close it.
4. When an option is clicked, we update the selected value and close the dropdown.
5. The component is fully controlled and reusable.

---

## 💡 Key Interview Points

- How do you detect a click outside a component?
- Why do we use `useRef` here?
- How would you make this dropdown accessible (keyboard support)?
- Difference between a controlled and uncontrolled dropdown
- How would you support multi-select?

---

## 🔥 Bonus Challenges

1. Add keyboard navigation (Arrow Up/Down + Enter)
2. Make the dropdown accept options as props (reusable)
3. Add a search input inside the dropdown to filter options
4. Support multi-select with checkboxes
```
