# 📦 JavaScript: Flatten Array with Depth Control

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Flatten%20Array-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

The native `Array.prototype.flat()` method can flatten nested arrays.

In interviews, you are often asked to implement your own version of `flat` that supports a **depth** parameter.

### Example:
```js
const arr = [1, [2, [3, [4, 5]]]];

flatten(arr, 1);  // [1, 2, [3, [4, 5]]]
flatten(arr, 2);  // [1, 2, 3, [4, 5]]
flatten(arr);     // [1, 2, 3, 4, 5]   (default depth = Infinity)
```

---

## 🎯 Problem Statement

Implement a `flatten` function that:

1. Takes an array and an optional `depth` parameter
2. Flattens the array up to the given depth
3. Defaults to complete flattening if depth is not provided
4. Does not use the built-in `Array.flat()` method

---

## 💻 Solution

```js
function flatten(arr, depth = Infinity) {
  const result = [];

  for (const item of arr) {
    if (Array.isArray(item) && depth > 0) {
      // Recursively flatten with reduced depth
      result.push(...flatten(item, depth - 1));
    } else {
      result.push(item);
    }
  }

  return result;
}
```

---

### Example Usage

```js
const nested = [1, [2, [3, [4, [5]]]], 6];

console.log(flatten(nested, 1));
// [1, 2, [3, [4, [5]]], 6]

console.log(flatten(nested, 2));
// [1, 2, 3, [4, [5]], 6]

console.log(flatten(nested, 3));
// [1, 2, 3, 4, [5], 6]

console.log(flatten(nested));        // full flatten
// [1, 2, 3, 4, 5, 6]

console.log(flatten(nested, 0));     // no flattening
// [1, [2, [3, [4, [5]]]], 6]
```

---

### Another Example

```js
const data = ["a", ["b", "c"], ["d", ["e", "f"]], "g"];

console.log(flatten(data, 1));
// ["a", "b", "c", "d", ["e", "f"], "g"]

console.log(flatten(data, 2));
// ["a", "b", "c", "d", "e", "f", "g"]
```

---

## 🧠 Explanation

1. We loop through every item in the array.
2. If the item is an array **and** we still have remaining depth → we recursively call `flatten` with `depth - 1`.
3. We use the spread operator (`...`) to push the flattened result into the final array.
4. If the item is not an array (or depth is 0) → we simply push it as is.
5. Default depth is `Infinity`, which means complete flattening.

This is a clean recursive solution.

---

## 💡 Key Interview Points

- Difference between `flat()` and `flatMap()`
- How does the depth parameter work in the native `Array.flat()`?
- Can you implement this without recursion? (Yes – using a stack)
- What happens if the array contains non-array values mixed in?
- Time and space complexity of this solution

---

## 🔥 Bonus Challenges

1. Implement the same function using a stack (iterative approach)
2. Write a version that removes falsy values while flattening
3. Implement `flatMap` using your `flatten` function
4. Handle cases where the input is not an array
```
