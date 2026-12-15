# 🟦 TypeScript: Interfaces & Optional Properties

![TypeScript](https://shields.io)
![Difficulty](https://shields.io)
![Topic](https://shields.io)
![Category](https://shields.io)

---

## 📌 Overview

### Interface
An **Interface** defines the structure (shape) of an object. It specifies what properties and methods an object must have.

### Optional & Readonly Properties
- **Optional Property (`?`)**: A property that may or may not be present on an object.
- **Readonly Property (`readonly`)**: A property that cannot be modified after the object is created.

---

## 🎯 Problem Statement

Practice the following:

1. Create a basic interface for an object
2. Use optional (`?`) and `readonly` properties
3. Extend an interface using the `extends` keyword
4. Define method signatures inside an interface

---

## 💻 Solution

```ts
// ============================================
// 1. Basic Interface
// ============================================

interface Employee {
  id: number;
  name: string;
  role: string;
}

const emp1: Employee = {
  id: 101,
  name: "Amit",
  role: "Frontend Developer"
};

// ============================================
// 2. Optional (?) & Readonly Properties
// ============================================

interface UserProfile {
  readonly id: number;
  username: string;
  bio?: string; // Optional property
  phone?: string;
}

const user1: UserProfile = {
  id: 1,
  username: "rahul_dev"
};

user1.username = "rahul_ts"; // Allowed
// user1.id = 2; // Error: Cannot assign to 'id' because it is a read-only property

// ============================================
// 3. Extending Interfaces
// ============================================

interface Person {
  name: string;
  age: number;
}

interface Developer extends Person {
  skills: string[];
  experienceYears: number;
}

const dev1: Developer = {
  name: "Priya",
  age: 25,
  skills: ["TypeScript", "React", "Node.js"],
  experienceYears: 2
};

// ============================================
// 4. Interface with Methods
// ============================================

interface Calculator {
  add(a: number, b: number): number;
  subtract(a: number, b: number): number;
}

const basicCalc: Calculator = {
  add(a, b) {
    return a + b;
  },
  subtract(a, b) {
    return a - b;
  }
};

console.log(basicCalc.add(10, 5)); // 15

// ============================================
// 5. Practical Example (API Response)
// ============================================

interface ApiResponse {
  status: number;
  message: string;
  data?: {
    userId: number;
    token: string;
  };
  error?: string;
}

const successResponse: ApiResponse = {
  status: 200,
  message: "Login successful",
  data: {
    userId: 501,
    token: "jwt_token_here"
  }
};

console.log(successResponse);
```

---

## 🧠 Explanation

- `interface` is mainly used to define object shapes and class contracts.
- Adding `?` after a property name makes it optional (`string | undefined`).
- `readonly` protects important fields like `id` from accidental mutation.
- `extends` allows one interface to inherit properties from another, avoiding code duplication.

---

## 💡 Key Interview Points

- `interface` vs `type` alias: Which one supports declaration merging? (`interface` supports it)
- Can an interface extend multiple interfaces? (Yes, separated by commas)
- What is the difference between `readonly` in TypeScript and `const` in JavaScript? (`const` is for variables, `readonly` is for object properties)
- How do optional properties behave under `strictNullChecks`?

---

## 🔥 Bonus Challenges

1. Create an interface `Product` with `readonly id`, `title`, `price`, and an optional `discount`
2. Extend `Product` to create `DigitalProduct` with a `fileSizeMB` property
3. Write a function `printProduct(item: Product)` that handles the optional `discount` safely
