# 🗂️ JavaScript: GroupBy Utility Function

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-GroupBy-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`groupBy` is a very useful utility function that groups items of an array based on a given key or a callback function.

It is commonly used when working with data (users by city, products by category, orders by status, etc.).

Many libraries (Lodash, Underscore) provide this function. In interviews, you are often asked to implement it yourself.

---

## 🎯 Problem Statement

Implement a `groupBy` function that:

1. Takes an array and a key (string) or a callback function
2. Returns an object where keys are the group names and values are arrays of matching items
3. Works with both property names and custom callback functions

---

## 💻 Solution

```js
function groupBy(array, keyOrFn) {
  return array.reduce((result, item) => {
    // Determine the group key
    const key = typeof keyOrFn === "function" 
      ? keyOrFn(item) 
      : item[keyOrFn];

    // Initialize the group if it doesn't exist
    if (!result[key]) {
      result[key] = [];
    }

    // Add the item to the group
    result[key].push(item);

    return result;
  }, {});
}
```

---

### Example 1: Group by property name

```js
const users = [
  { name: "Rahul", city: "Delhi", age: 28 },
  { name: "Priya", city: "Mumbai", age: 25 },
  { name: "Amit", city: "Delhi", age: 32 },
  { name: "Sneha", city: "Bangalore", age: 27 },
  { name: "Vikram", city: "Mumbai", age: 30 }
];

const byCity = groupBy(users, "city");
console.log(byCity);

/*
{
  Delhi: [
    { name: "Rahul", city: "Delhi", age: 28 },
    { name: "Amit", city: "Delhi", age: 32 }
  ],
  Mumbai: [
    { name: "Priya", city: "Mumbai", age: 25 },
    { name: "Vikram", city: "Mumbai", age: 30 }
  ],
  Bangalore: [
    { name: "Sneha", city: "Bangalore", age: 27 }
  ]
}
*/
```

---

### Example 2: Group by callback function

```js
const products = [
  { name: "Laptop", price: 55000 },
  { name: "Mobile", price: 25000 },
  { name: "Headphones", price: 2000 },
  { name: "Watch", price: 8000 },
  { name: "Book", price: 500 }
];

const byPriceRange = groupBy(products, (product) => {
  if (product.price < 5000) return "Budget";
  if (product.price < 30000) return "Mid-range";
  return "Premium";
});

console.log(byPriceRange);
```

---

### Example 3: Group numbers by even/odd

```js
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const evenOdd = groupBy(numbers, (num) => (num % 2 === 0 ? "Even" : "Odd"));
console.log(evenOdd);

/*
{
  Odd: [1, 3, 5, 7, 9],
  Even: [2, 4, 6, 8, 10]
}
*/
```

---

## 🧠 Explanation

1. We use `reduce` to build the final object.
2. For each item we calculate the group key:
   - If a function is passed → call the function
   - If a string is passed → use it as a property name
3. If the group doesn’t exist yet, we create an empty array.
4. We push the current item into the correct group.
5. Finally we return the accumulated object.

---

## 💡 Key Interview Points

- How does `reduce` help in implementing `groupBy`?
- Difference between grouping by a property vs a callback
- How would you handle nested properties (e.g. `"address.city"`)?
- Time and space complexity of this solution
- How does Lodash `_.groupBy` work differently?

---

## 🔥 Bonus Challenges

1. Support nested keys like `"address.city"`
2. Create a `countBy` function (similar but returns counts instead of arrays)
3. Implement `groupBy` without using `reduce` (using `for...of`)
```
