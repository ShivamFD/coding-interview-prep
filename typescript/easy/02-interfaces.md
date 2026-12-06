# 🟦 TypeScript: Interfaces

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Interfaces-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

An **Interface** in TypeScript defines the shape of an object.

It tells the compiler what properties and methods an object should have.

### Why use Interfaces?
- Better code readability
- Catches errors at compile time
- Great for defining contracts (API responses, props, etc.)
- Can be extended and reused

---

## 🎯 Problem Statement

Create interfaces and use them for:

1. A simple `User` object
2. A function that accepts a typed object
3. Optional properties
4. An array of typed objects

---

## 💻 Solution

```ts
// ============================================
// 1. Basic Interface
// ============================================

interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

const user1: User = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com",
  age: 28
};

// ============================================
// 2. Optional Properties
// ============================================

interface Product {
  id: number;
  name: string;
  price: number;
  description?: string;   // optional
  inStock?: boolean;      // optional
}

const product1: Product = {
  id: 101,
  name: "Laptop",
  price: 55000
  // description and inStock are optional
};

const product2: Product = {
  id: 102,
  name: "Mobile",
  price: 25000,
  description: "Latest smartphone",
  inStock: true
};

// ============================================
// 3. Function with Interface
// ============================================

function printUser(user: User): void {
  console.log(`ID: ${user.id}`);
  console.log(`Name: ${user.name}`);
  console.log(`Email: ${user.email}`);
  console.log(`Age: ${user.age}`);
}

printUser(user1);

// ============================================
// 4. Array of Interfaces
// ============================================

const users: User[] = [
  { id: 1, name: "Rahul", email: "rahul@example.com", age: 28 },
  { id: 2, name: "Priya", email: "priya@example.com", age: 25 },
  { id: 3, name: "Amit", email: "amit@example.com", age: 32 }
];

users.forEach((user) => {
  console.log(`${user.name} (${user.age} years old)`);
});

// ============================================
// 5. Interface for Function Type
// ============================================

interface MathOperation {
  (a: number, b: number): number;
}

const add: MathOperation = (x, y) => x + y;
const multiply: MathOperation = (x, y) => x * y;

console.log(add(10, 5));       // 15
console.log(multiply(10, 5));  // 50
```

---

## 🧠 Explanation

- `interface` defines the structure of an object.
- Use `?` to make a property optional.
- You can type function parameters and return values using interfaces.
- You can create arrays of interface types: `User[]`.
- Interfaces can also describe function signatures.

---

## 💡 Key Interview Points

- Difference between `interface` and `type`
- What are optional properties?
- Can interfaces be extended? (Yes – using `extends`)
- When should you use an interface?
- Does an interface exist at runtime? (No – it is removed during compilation)

---

## 🔥 Bonus Challenges

1. Create an interface `Book` with properties: `title`, `author`, `pages`, and optional `genre`
2. Create a function that takes a `Book` and returns a summary string
3. Create an array of books and filter books with more than 300 pages
```
