# 🔢 JavaScript: Array reduce() Basics

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Array.reduce-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`reduce()` is one of the most powerful array methods in JavaScript.

It executes a reducer function on each element of the array and returns a **single accumulated value**.

### Common use cases:
- Sum of numbers
- Finding maximum / minimum
- Counting occurrences
- Flattening arrays
- Building objects

---

## 🎯 Problem Statement

Given the following arrays, solve the tasks using `reduce()`.

```js
const numbers = [10, 20, 30, 40, 50];
const fruits = ["apple", "banana", "apple", "orange", "banana", "apple"];
const users = [
  { name: "Rahul", age: 28 },
  { name: "Priya", age: 25 },
  { name: "Amit", age: 32 }
];
```

---

## 💻 Solutions

### 🔹 Task 1: Calculate the sum of all numbers

```js
const sum = numbers.reduce((acc, curr) => acc + curr, 0);
console.log(sum); // 150
```

---

### 🔹 Task 2: Find the maximum number

```js
const max = numbers.reduce((acc, curr) => (curr > acc ? curr : acc), numbers[0]);
console.log(max); // 50
```

---

### 🔹 Task 3: Count how many times each fruit appears

```js
const count = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});

console.log(count);
// { apple: 3, banana: 2, orange: 1 }
```

---

### 🔹 Task 4: Get the total age of all users

```js
const totalAge = users.reduce((acc, user) => acc + user.age, 0);
console.log(totalAge); // 85
```

---

### 🔹 Task 5: Create an array of only names

```js
const names = users.reduce((acc, user) => {
  acc.push(user.name);
  return acc;
}, []);

console.log(names); // ["Rahul", "Priya", "Amit"]
```

---

### 🔹 Task 6: Flatten a nested array

```js
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, curr) => acc.concat(curr), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]
```

---

## 🧠 Explanation

- `reduce` takes a callback with at least two parameters: `accumulator` and `currentValue`.
- The second argument of `reduce` is the **initial value** of the accumulator.
- Always provide an initial value (especially for empty arrays).
- `reduce` is extremely flexible — you can return any type of value (number, object, array, etc.).

---

## 💡 Key Interview Points

- What is the purpose of the initial value?
- What happens if you don’t provide an initial value?
- Difference between `reduce` and `reduceRight`
- Can `map` and `filter` be implemented using `reduce`? (Yes)

---

## 🔥 Bonus Challenges

1. Find the minimum number using `reduce`
2. Count the total number of characters in the `fruits` array
3. Create an object where the key is the user name and the value is their age
```
