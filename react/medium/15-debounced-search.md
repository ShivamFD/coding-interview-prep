# ⚛️ React: Debounced Search Input

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Debounced%20Search-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

Debouncing is a technique used to limit how often a function is executed.

In search inputs, we don’t want to filter or call an API on every keystroke.  
Instead, we wait until the user stops typing for a short time (e.g. 300–500ms).

This improves performance and reduces unnecessary work.

---

## 🎯 Problem Statement

Create a search component that:

1. Has a controlled input
2. Filters a list of products
3. Uses **debounce** so filtering happens only after the user stops typing
4. Shows a loading indicator while waiting
5. Displays the filtered results

---

## 💻 Solution

```jsx
import { useState, useEffect } from "react";

const products = [
  { id: 1, name: "Laptop", category: "Electronics" },
  { id: 2, name: "Mobile", category: "Electronics" },
  { id: 3, name: "Headphones", category: "Electronics" },
  { id: 4, name: "Shirt", category: "Fashion" },
  { id: 5, name: "Jeans", category: "Fashion" },
  { id: 6, name: "Book", category: "Education" },
  { id: 7, name: "Watch", category: "Electronics" },
  { id: 8, name: "Shoes", category: "Fashion" },
  { id: 9, name: "Tablet", category: "Electronics" },
  { id: 10, name: "Jacket", category: "Fashion" }
];

function DebouncedSearch() {
  const [searchTerm, setSearchTerm] = useState("");
  const [debouncedTerm, setDebouncedTerm] = useState("");
  const [isLoading, setIsLoading] = useState(false);

  // Debounce logic
  useEffect(() => {
    setIsLoading(true);

    const timer = setTimeout(() => {
      setDebouncedTerm(searchTerm);
      setIsLoading(false);
    }, 400); // 400ms delay

    return () => {
      clearTimeout(timer);
    };
  }, [searchTerm]);

  // Filter using the debounced value
  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(debouncedTerm.toLowerCase()) ||
    product.category.toLowerCase().includes(debouncedTerm.toLowerCase())
  );

  return (
    <div style={{ maxWidth: "500px", margin: "40px auto", fontFamily: "sans-serif" }}>
      <h2>Debounced Search</h2>

      <input
        type="text"
        placeholder="Search products..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        style={{
          width: "100%",
          padding: "12px",
          fontSize: "16px",
          boxSizing: "border-box",
          marginBottom: "16px"
        }}
      />

      {isLoading && <p style={{ color: "#666" }}>Searching...</p>}

      {!isLoading && (
        <>
          <p style={{ color: "#555" }}>
            Showing {filteredProducts.length} result(s)
            {debouncedTerm && ` for "${debouncedTerm}"`}
          </p>

          <ul style={{ listStyle: "none", padding: 0 }}>
            {filteredProducts.map((product) => (
              <li
                key={product.id}
                style={{
                  padding: "12px",
                  border: "1px solid #ddd",
                  borderRadius: "6px",
                  marginBottom: "8px"
                }}
              >
                <strong>{product.name}</strong>
                <span style={{ color: "#666", marginLeft: "8px" }}>
                  ({product.category})
                </span>
              </li>
            ))}
          </ul>

          {filteredProducts.length === 0 && (
            <p style={{ color: "#888" }}>No products found.</p>
          )}
        </>
      )}
    </div>
  );
}

export default DebouncedSearch;
```

---

## 🧠 Explanation

1. `searchTerm` → updates immediately on every keystroke (controlled input).
2. `debouncedTerm` → updates only after the user stops typing for 400ms.
3. We use `useEffect` + `setTimeout` to create the debounce behavior.
4. The cleanup function (`clearTimeout`) is very important — it cancels the previous timer.
5. Filtering is done using `debouncedTerm`, not `searchTerm`.

---

## 💡 Key Interview Points

- What is the difference between debouncing and throttling?
- Why do we need a cleanup function in the `useEffect`?
- How would you create a reusable `useDebounce` custom hook?
- When should you debounce vs throttle?
- How would you debounce an API call instead of local filtering?

---

## 🔥 Bonus Challenges

1. Extract the debounce logic into a custom hook `useDebounce(value, delay)`
2. Add a clear button to reset the search
3. Highlight the matching text in the results
4. Simulate an API call with `setTimeout` instead of filtering local data
```
