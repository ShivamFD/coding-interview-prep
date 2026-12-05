# 🏁 JavaScript: Implement Promise.race

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Promise.race-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`Promise.race` takes an iterable of promises and returns a new Promise that settles as soon as **the first** promise settles (either resolves or rejects).

### Key Behavior:
- Returns the result of the **first settled** promise
- Can be either fulfilled or rejected
- Very useful for timeouts

### Comparison

| Method               | Settles when...                     | Result                          |
|----------------------|-------------------------------------|---------------------------------|
| `Promise.all`        | All promises resolve                | Array of values                 |
| `Promise.allSettled` | All promises settle                 | Array of status objects         |
| `Promise.race`       | First promise settles               | Value or reason of the first one|
| `Promise.any`        | First promise fulfills              | Value of the first fulfilled one|

---

## 🎯 Problem Statement

Implement your own version of `Promise.race` called `myRace`.

Requirements:
1. Accept an array of promises (or values)
2. Return a new Promise
3. Settle as soon as the first promise settles
4. Handle non-promise values correctly

---

## 💻 Solution

```js
function myRace(promises) {
  return new Promise((resolve, reject) => {
    if (!Array.isArray(promises)) {
      return reject(new TypeError("Argument must be an array"));
    }

    if (promises.length === 0) {
      // Native Promise.race with empty array never settles
      // We can keep the same behavior or resolve immediately
      return;
    }

    promises.forEach((promise) => {
      Promise.resolve(promise)
        .then(resolve)
        .catch(reject);
    });
  });
}
```

---

### Example Usage

```js
const p1 = new Promise((resolve) => setTimeout(() => resolve("First"), 1000));
const p2 = new Promise((resolve) => setTimeout(() => resolve("Second"), 500));
const p3 = new Promise((_, reject) => setTimeout(() => reject("Error"), 800));

myRace([p1, p2, p3])
  .then((result) => console.log("Winner:", result))
  .catch((error) => console.log("Error:", error));

// Output: Winner: Second
```

---

### Practical Example: Timeout Pattern

```js
function fetchWithTimeout(url, timeout = 3000) {
  const fetchPromise = fetch(url).then((res) => res.json());

  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error("Request timed out")), timeout);
  });

  return myRace([fetchPromise, timeoutPromise]);
}

// Usage
fetchWithTimeout("https://jsonplaceholder.typicode.com/users/1", 2000)
  .then((data) => console.log(data))
  .catch((err) => console.log(err.message));
```

---

## 🧠 Explanation

1. We create a new Promise.
2. We loop through all the given promises.
3. We convert each item to a Promise using `Promise.resolve()`.
4. As soon as any promise resolves → we call `resolve`.
5. As soon as any promise rejects → we call `reject`.
6. Because a Promise can only settle once, the first one to settle wins.

---

## 💡 Key Interview Points

- Difference between `Promise.race` and `Promise.any`
- What happens when you pass an empty array?
- How can you implement a timeout using `Promise.race`?
- Does `Promise.race` cancel the other promises? (No)
- Real-world use cases (timeouts, fastest API response, etc.)

---

## 🔥 Bonus Challenges

1. Implement `myPromiseAny`
2. Create a `timeout` utility function using your `myRace`
3. Write a function that races multiple API calls and returns the fastest response
```
