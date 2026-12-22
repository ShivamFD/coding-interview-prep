# 🎯 JavaScript: Implement Promise.any

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Promise.any-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`Promise.any` takes an iterable of promises and returns a single Promise.

### Behavior:
- Fulfills as soon as **any** of the input promises fulfills
- Rejects only if **all** of the input promises reject
- When it rejects, it throws an `AggregateError` containing all rejection reasons

### Comparison with other Promise combinators

| Method               | Resolves when...                  | Rejects when...                     |
|----------------------|-----------------------------------|-------------------------------------|
| `Promise.all`        | All promises fulfill              | Any promise rejects                 |
| `Promise.allSettled` | All promises settle               | Never rejects                       |
| `Promise.race`       | First promise settles             | First promise rejects               |
| `Promise.any`        | First promise fulfills            | All promises reject                 |

---

## 🎯 Problem Statement

Implement your own version of `Promise.any` called `myAny`.

Requirements:
1. Accept an array of promises (or values)
2. Resolve with the value of the first fulfilled promise
3. Reject with an `AggregateError` if all promises reject
4. Handle empty arrays correctly
5. Handle non-promise values

---

## 💻 Solution

```js
function myAny(promises) {
  return new Promise((resolve, reject) => {
    if (!Array.isArray(promises)) {
      return reject(new TypeError("Argument must be an array"));
    }

    const total = promises.length;

    // Empty array → reject immediately
    if (total === 0) {
      return reject(new AggregateError([], "All promises were rejected"));
    }

    const errors = new Array(total);
    let rejectedCount = 0;

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then((value) => {
          resolve(value); // First success wins
        })
        .catch((error) => {
          errors[index] = error;
          rejectedCount++;

          // All promises rejected
          if (rejectedCount === total) {
            reject(new AggregateError(errors, "All promises were rejected"));
          }
        });
    });
  });
}
```

---

### Example Usage

```js
const p1 = Promise.reject("Error 1");
const p2 = new Promise((resolve) => setTimeout(() => resolve("Success!"), 500));
const p3 = Promise.reject("Error 3");

myAny([p1, p2, p3])
  .then((result) => console.log("Resolved:", result))   // Resolved: Success!
  .catch((error) => console.log("Rejected:", error));
```

---

### Example: All promises reject

```js
myAny([
  Promise.reject("Fail 1"),
  Promise.reject("Fail 2"),
  Promise.reject("Fail 3")
])
  .then((result) => console.log(result))
  .catch((error) => {
    console.log(error instanceof AggregateError); // true
    console.log(error.errors); // ["Fail 1", "Fail 2", "Fail 3"]
    console.log(error.message); // All promises were rejected
  });
```

---

### Practical Example: First successful API response

```js
function fetchFromServer(server) {
  return fetch(server)
    .then((res) => {
      if (!res.ok) throw new Error("Server error");
      return res.json();
    });
}

myAny([
  fetchFromServer("https://server1.example.com/data"),
  fetchFromServer("https://server2.example.com/data"),
  fetchFromServer("https://server3.example.com/data")
])
  .then((data) => console.log("Got data from first available server:", data))
  .catch((err) => console.log("All servers failed:", err.errors));
```

---

## 🧠 Explanation

1. We convert every item to a Promise using `Promise.resolve()`.
2. As soon as any promise fulfills → we immediately resolve the main promise.
3. We collect all rejection reasons in an array.
4. Only when **every** promise has rejected do we reject with an `AggregateError`.
5. An empty array rejects immediately (same behavior as native `Promise.any`).

---

## 💡 Key Interview Points

- Difference between `Promise.any` and `Promise.race`
- What is `AggregateError`?
- What happens when the input array is empty?
- Real-world use cases (fallback APIs, multiple mirrors, etc.)
- Does `Promise.any` cancel the other promises? (No)

---

## 🔥 Bonus Challenges

1. Implement a version that also returns which promise resolved first (index)
2. Add support for a timeout using `Promise.race` + `myAny`
3. Write a function that uses `myAny` to get data from the fastest of multiple APIs
```
