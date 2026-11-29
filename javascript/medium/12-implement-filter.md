# 🧹 JavaScript: Implement Array.prototype.filter (Polyfill)

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Array.filter%20Polyfill-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`Array.prototype.filter` creates a **new array** containing only the elements that pass a test provided by a callback function.

### Key points:
- Does **not** mutate the original array
- Returns a new array (can be empty)
- Callback receives `(currentValue, index, array)`

Writing a polyfill for `filter` is a very common interview question.

---

## 🎯 Problem Statement

Implement your own version of `Array.prototype.filter` called `myFilter`.

Requirements:
1. It should work like the native `filter`
2. It should not change the original array
3. The callback should receive `currentValue`, `index`, and the original array
4. Support the optional `thisArg` parameter

---

## 💻 Solution

```js
Array.prototype.myFilter = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  const result = [];
  const array = this;

  for (let i = 0; i < array.length; i++) {
    // Handle sparse arrays
    if (i in array) {
      const value = array[i];
      if (callback.call(thisArg, value, i, array)) {
        result.push(value);
      }
    }
  }

  return result;
};
```

---

### Example Usage

```js
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const evenNumbers = numbers.myFilter((num) => num % 2 === 0);
console.log(evenNumbers); // [2, 4, 6, 8, 10]

const greaterThanFive = numbers.myFilter((num) => num > 5);
console.log(greaterThanFive); // [6, 7, 8, 9, 10]
```

---

### Another Example

```js
const users = [
  { name: "Rahul", active: true, age: 28 },
  { name: "Priya", active: false, age: 25 },
  { name: "Amit", active: true, age: 32 },
  { name: "Sneha", active: true, age: 27 }
];

const activeUsers = users.myFilter((user) => user.active);
console.log(activeUsers);
// [
//   { name: "Rahul", active: true, age: 28 },
//   { name: "Amit", active: true, age: 32 },
//   { name: "Sneha", active: true, age: 27 }
// ]

const youngActiveUsers = users.myFilter(
  (user) => user.active && user.age < 30
);
console.log(youngActiveUsers);
```

---

## 🧠 Explanation

1. We check that the callback is a function.
2. We create an empty `result` array.
3. We loop through the original array.
4. `i in array` helps us correctly handle sparse arrays.
5. We call the callback using `.call(thisArg, ...)` so the correct `this` value is used.
6. If the callback returns a truthy value, we push the element into the result.
7. Finally we return the new filtered array.

---

## 💡 Key Interview Points

- Difference between `map`, `filter`, and `forEach`
- Does `filter` mutate the original array? (No)
- What happens when no element passes the test? (Returns empty array)
- How does `filter` handle sparse arrays?
- Can you implement `filter` using `reduce`?

---

## 🔥 Bonus Challenges

1. Implement `myFilter` using `reduce`
2. Implement `myFind` polyfill
3. Implement `mySome` and `myEvery` polyfills
4. Write a version that works on array-like objects
```
