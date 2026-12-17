# 🔄 JavaScript: Implement a Retry Function

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Retry%20Function-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

A **Retry** function automatically re-attempts a failed asynchronous operation a certain number of times.

This is very useful when dealing with:
- Network requests
- Unstable APIs
- Temporary failures

Many production applications use retry logic with exponential backoff.

---

## 🎯 Problem Statement

Implement a `retry` function that:

1. Accepts an async function
2. Accepts the number of retries
3. Keeps trying until the function succeeds or retries are exhausted
4. Returns the result if successful
5. Throws the last error if all attempts fail

---

## 💻 Solution

```js
async function retry(fn, retries = 3, delay = 1000) {
  let lastError;

  for (let attempt = 1; attempt <= retries; attempt++) {
    try {
      const result = await fn();
      return result; // Success → return immediately
    } catch (error) {
      lastError = error;
      console.log(`Attempt ${attempt} failed. Retries left: ${retries - attempt}`);

      if (attempt < retries) {
        // Wait before next attempt
        await new Promise((resolve) => setTimeout(resolve, delay));
      }
    }
  }

  // All retries failed
  throw lastError;
}
```

---

### Example Usage

```js
// Simulated unstable API
let attemptCount = 0;

function unstableApi() {
  return new Promise((resolve, reject) => {
    attemptCount++;
    console.log(`Calling API... (attempt ${attemptCount})`);

    if (attemptCount < 3) {
      reject(new Error("Network error"));
    } else {
      resolve({ data: "Success after retries!" });
    }
  });
}

// Using the retry function
retry(unstableApi, 5, 500)
  .then((result) => {
    console.log("Final Result:", result);
  })
  .catch((error) => {
    console.log("All retries failed:", error.message);
  });
```

---

### Example with Fetch

```js
async function fetchUser(id) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }
  return response.json();
}

retry(() => fetchUser(1), 3, 1000)
  .then((user) => console.log(user))
  .catch((err) => console.log(err.message));
```

---

## 🧠 Explanation

1. We loop from 1 to the maximum number of retries.
2. Inside the loop we try to execute the async function.
3. If it succeeds → we return the result immediately.
4. If it fails → we store the error and wait for a short delay.
5. After all attempts fail, we throw the last error.

This pattern is simple but extremely useful in real applications.

---

## 💡 Key Interview Points

- Why do we need retry logic?
- What is exponential backoff? How would you implement it?
- Difference between retry and circuit breaker patterns
- Should we retry on every type of error? (No – only on temporary/network errors)
- How would you add a condition to stop retrying on certain errors?

---

## 🔥 Bonus Challenges

1. Implement exponential backoff (delay increases with each attempt)
2. Add a custom condition function that decides whether to retry or not
3. Create a version that works with both async functions and Promises
4. Add a timeout for each individual attempt
```
