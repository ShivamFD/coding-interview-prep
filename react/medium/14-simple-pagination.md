# ⚛️ React: Simple Pagination

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Pagination-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Pagination is used when we have a large list of items and want to show them page by page.

This problem teaches you:
- Calculating total pages
- Slicing data for the current page
- Managing current page state
- Disabling Previous / Next buttons

---

## 🎯 Problem Statement

Create a pagination component that:

1. Shows a list of items (10 items total)
2. Displays 3 items per page
3. Has Previous and Next buttons
4. Shows the current page number
5. Disables buttons when appropriate

---

## 💻 Solution

```jsx
import { useState } from "react";

const items = [
  "Laptop", "Mobile", "Headphones", "Keyboard", "Mouse",
  "Monitor", "Tablet", "Smartwatch", "Speaker", "Camera"
];

const ITEMS_PER_PAGE = 3;

function Pagination() {
  const [currentPage, setCurrentPage] = useState(1);

  const totalPages = Math.ceil(items.length / ITEMS_PER_PAGE);

  // Calculate start and end index
  const startIndex = (currentPage - 1) * ITEMS_PER_PAGE;
  const endIndex = startIndex + ITEMS_PER_PAGE;

  const currentItems = items.slice(startIndex, endIndex);

  const goToPrevious = () => {
    setCurrentPage((prev) => Math.max(prev - 1, 1));
  };

  const goToNext = () => {
    setCurrentPage((prev) => Math.min(prev + 1, totalPages));
  };

  return (
    <div style={{ maxWidth: "400px", margin: "40px auto", fontFamily: "sans-serif" }}>
      <h2>Pagination Example</h2>

      {/* Items */}
      <ul style={{ listStyle: "none", padding: 0 }}>
        {currentItems.map((item, index) => (
          <li
            key={startIndex + index}
            style={{
              padding: "12px",
              border: "1px solid #ddd",
              borderRadius: "6px",
              marginBottom: "8px"
            }}
          >
            {item}
          </li>
        ))}
      </ul>

      {/* Pagination Controls */}
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: "20px" }}>
        <button
          onClick={goToPrevious}
          disabled={currentPage === 1}
          style={{
            padding: "8px 16px",
            cursor: currentPage === 1 ? "not-allowed" : "pointer",
            opacity: currentPage === 1 ? 0.5 : 1
          }}
        >
          Previous
        </button>

        <span>
          Page {currentPage} of {totalPages}
        </span>

        <button
          onClick={goToNext}
          disabled={currentPage === totalPages}
          style={{
            padding: "8px 16px",
            cursor: currentPage === totalPages ? "not-allowed" : "pointer",
            opacity: currentPage === totalPages ? 0.5 : 1
          }}
        >
          Next
        </button>
      </div>
    </div>
  );
}

export default Pagination;
```

---

## 🧠 Explanation

1. We calculate `totalPages` using `Math.ceil(items.length / ITEMS_PER_PAGE)`.
2. We find the start and end index for the current page.
3. We use `.slice()` to get only the items for the current page.
4. Previous button is disabled on the first page.
5. Next button is disabled on the last page.
6. We use functional updates to safely change the page number.

---

## 💡 Key Interview Points

- How do you calculate the total number of pages?
- Why do we use `Math.ceil`?
- How would you implement page number buttons (1, 2, 3…)?
- How would you handle pagination with API data (server-side)?
- Difference between client-side and server-side pagination

---

## 🔥 Bonus Challenges

1. Add page number buttons (1 2 3 …)
2. Make `ITEMS_PER_PAGE` configurable with a dropdown
3. Show a message when there are no items
4. Combine this with a search filter
```
