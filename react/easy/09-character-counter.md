# ⚛️ React: Character Counter

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Character%20Counter-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

A character counter is a common UI feature in forms, tweets, comments, and bio sections.

This problem helps you practice:
- Controlled input
- Derived values (no extra state needed)
- Conditional styling
- Simple validation feedback

---

## 🎯 Problem Statement

Create a component that:

1. Has a text input (or textarea)
2. Shows the current number of characters
3. Has a maximum limit of 100 characters
4. Changes the counter color when the limit is close or exceeded
5. Disables the submit button when the limit is exceeded

---

## 💻 Solution

```jsx
import { useState } from "react";

function CharacterCounter() {
  const [text, setText] = useState("");
  const maxLength = 100;

  const remaining = maxLength - text.length;
  const isOverLimit = text.length > maxLength;

  const handleChange = (e) => {
    setText(e.target.value);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!isOverLimit) {
      alert("Submitted: " + text);
    }
  };

  return (
    <div style={{ maxWidth: "400px", margin: "40px auto", fontFamily: "sans-serif" }}>
      <h2>Character Counter</h2>

      <form onSubmit={handleSubmit}>
        <textarea
          value={text}
          onChange={handleChange}
          placeholder="Type something..."
          rows={4}
          style={{
            width: "100%",
            padding: "10px",
            fontSize: "16px",
            boxSizing: "border-box",
            borderColor: isOverLimit ? "red" : "#ccc"
          }}
        />

        <div
          style={{
            marginTop: "8px",
            textAlign: "right",
            color: isOverLimit ? "red" : remaining <= 20 ? "orange" : "#666"
          }}
        >
          {text.length} / {maxLength}
        </div>

        <button
          type="submit"
          disabled={isOverLimit || text.trim() === ""}
          style={{
            marginTop: "12px",
            padding: "8px 16px",
            cursor: isOverLimit || text.trim() === "" ? "not-allowed" : "pointer"
          }}
        >
          Submit
        </button>
      </form>
    </div>
  );
}

export default CharacterCounter;
```

---

## 🧠 Explanation

- We only need one state: `text`.
- `remaining` and `isOverLimit` are derived values (calculated from `text`).
- The counter color changes based on how many characters are left.
- The submit button is disabled when the text is empty or over the limit.
- This is a classic controlled component pattern.

---

## 💡 Key Interview Points

- What is a controlled component?
- Why don’t we need extra state for the character count?
- How would you prevent the user from typing more than the limit?
- Difference between `disabled` and conditionally rendering the button

---

## 🔥 Bonus Challenges

1. Prevent typing more than 100 characters (hard limit)
2. Show a warning message when remaining characters are less than 20
3. Add a clear button that resets the text
```
