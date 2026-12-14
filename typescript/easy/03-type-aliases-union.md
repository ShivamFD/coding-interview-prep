# 🟦 TypeScript: Type Aliases & Union Types

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Type%20Aliases%20%26%20Union-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

### Type Alias
A **Type Alias** creates a new name for an existing type. It makes code more readable and reusable.

### Union Type
A **Union Type** allows a value to be one of several types. It is written using the `|` (pipe) symbol.

---

## 🎯 Problem Statement

Practice the following:

1. Create type aliases for common types
2. Use union types for variables and function parameters
3. Combine type aliases with union types
4. Use union types with arrays

---

## 💻 Solution

```ts
// ============================================
// 1. Basic Type Aliases
// ============================================

type ID = number;
type UserName = string;
type IsActive = boolean;

let userId: ID = 101;
let name: UserName = "Rahul";
let active: IsActive = true;

// ============================================
// 2. Type Alias for Object
// ============================================

type User = {
  id: number;
  name: string;
  email: string;
};

const user1: User = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com"
};

// ============================================
// 3. Union Types
// ============================================

let value: string | number;

value = "Hello";
value = 42;
// value = true; // Error

function printId(id: string | number): void {
  console.log("ID:", id);
}

printId(101);
printId("A-101");

// ============================================
// 4. Union with Type Alias
// ============================================

type Status = "pending" | "approved" | "rejected";

let currentStatus: Status = "pending";
currentStatus = "approved";
// currentStatus = "done"; // Error

type Result = "success" | "error" | "loading";

function handleResult(result: Result): void {
  if (result === "success") {
    console.log("Operation successful");
  } else if (result === "error") {
    console.log("Something went wrong");
  } else {
    console.log("Loading...");
  }
}

// ============================================
// 5. Array of Union Types
// ============================================

let mixedArray: (string | number)[] = ["Rahul", 28, "Delhi", 100];

// ============================================
// 6. Practical Example
// ============================================

type PaymentMethod = "credit_card" | "upi" | "net_banking" | "cash";

type Order = {
  id: number;
  amount: number;
  method: PaymentMethod;
  status: "pending" | "completed" | "failed";
};

const order1: Order = {
  id: 1001,
  amount: 2500,
  method: "upi",
  status: "completed"
};

console.log(order1);
```

---

## 🧠 Explanation

- `type` keyword creates a reusable name for any type.
- Union types (`|`) allow multiple possible types.
- String literal unions (like `"pending" | "approved"`) are very useful for fixed sets of values.
- Combining type aliases + unions makes the code cleaner and safer.

---

## 💡 Key Interview Points

- Difference between `type` and `interface`
- When should you use a union type?
- What are string literal types?
- Can a union type have more than two types? (Yes)
- Does TypeScript narrow the type inside `if` checks? (Yes – type narrowing)

---

## 🔥 Bonus Challenges

1. Create a type `Role = "admin" | "user" | "guest"`
2. Create a function that accepts a `Role` and returns a different message for each
3. Create a type for a Product that can have `price` as either `number` or `"free"`
```
