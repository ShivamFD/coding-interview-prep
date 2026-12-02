# 🟦 TypeScript: Basic Types & Type Annotations

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Basic%20Types-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

TypeScript is a typed superset of JavaScript.  
It adds **static type checking** so that many errors can be caught at compile time instead of runtime.

### Why TypeScript?
- Better tooling and autocomplete
- Catches bugs early
- Makes code more readable and maintainable
- Excellent for large applications

---

## 🎯 Problem Statement

Create a TypeScript file that demonstrates the most important basic types and type annotations.

You should cover:

1. Primitive types (`string`, `number`, `boolean`)
2. Arrays
3. Type annotations on variables
4. Type annotations on function parameters and return values
5. The special types `any`, `void`, and `null` / `undefined`

---

## 💻 Solution

```ts
// ============================================
// 1. Primitive Types
// ============================================

let userName: string = "Rahul";
let age: number = 28;
let isActive: boolean = true;

// You can also let TypeScript infer the type
let city = "Delhi";          // inferred as string
let score = 95;              // inferred as number

// ============================================
// 2. Arrays
// ============================================

let numbers: number[] = [10, 20, 30, 40];
let names: string[] = ["Rahul", "Priya", "Amit"];

// Alternative syntax
let scores: Array<number> = [85, 90, 78];

// ============================================
// 3. Function Parameter & Return Types
// ============================================

function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string): string {
  return `Hello, ${name}!`;
}

function logMessage(message: string): void {
  console.log(message);
  // void means the function does not return anything useful
}

// ============================================
// 4. Special Types
// ============================================

let data: any = 10;          // can be anything (avoid when possible)
data = "Hello";
data = true;

let nothing: null = null;
let notDefined: undefined = undefined;

// ============================================
// 5. Practical Example
// ============================================

function createUser(name: string, age: number, isAdmin: boolean): string {
  return `User: ${name}, Age: ${age}, Admin: ${isAdmin}`;
}

const result = createUser("Rahul", 28, false);
console.log(result);

// ============================================
// 6. Array of Objects (simple version)
// ============================================

let users: { name: string; age: number }[] = [
  { name: "Rahul", age: 28 },
  { name: "Priya", age: 25 }
];

console.log(users[0].name); // Rahul
```

---

## 🧠 Explanation

| Type          | Description                                      |
|---------------|--------------------------------------------------|
| `string`      | Text values                                      |
| `number`      | Both integers and floating-point numbers         |
| `boolean`     | `true` or `false`                                |
| `number[]`    | Array of numbers                                 |
| `void`        | Function does not return a value                 |
| `any`         | Turns off type checking (use sparingly)          |
| `null` / `undefined` | Represent empty values                     |

TypeScript can often **infer** the type, but writing explicit annotations makes the code clearer and safer.

---

## 💡 Key Interview Points

- What is the difference between TypeScript and JavaScript?
- What are type annotations?
- When should you use `any`? (Ideally almost never)
- Difference between `void` and `undefined`
- Does TypeScript code run directly in the browser? (No – it is compiled to JavaScript)

---

## 🔥 Bonus Challenges

1. Create a function `multiply` that accepts two numbers and returns their product
2. Create an array of strings and write a function that returns the longest string
3. Try assigning a wrong type (e.g. string to a number variable) and observe the error
```
