# 🟦 TypeScript: Functions, Default & Rest Parameters

![TypeScript](https://shields.io)
![Difficulty](https://shields.io)
![Topic](https://shields.io)
![Category](https://shields.io)

---

## 📌 Overview

### Typed Functions
In TypeScript, you can specify the types of **parameters** and the **return value** of a function. This prevents passing wrong arguments and ensures predictable outputs.

### Parameter Types
- **Optional Parameter (`?`)**: Parameters that don't have to be passed when calling the function.
- **Default Parameter (`=`)**: Parameters that automatically take a fallback value if `undefined` or omitted.
- **Rest Parameter (`...`)**: Collects multiple arguments into a strongly-typed array.

---

## 🎯 Problem Statement

Practice the following:

1. Write functions with typed parameters and return types
2. Use optional (`?`) and default parameters
3. Handle multiple arguments with rest parameters (`...`)
4. Define function type signatures for callbacks

---

## 💻 Solution

```ts
// ============================================
// 1. Basic Typed Function & Arrow Function
// ============================================

function add(a: number, b: number): number {
  return a + b;
}

const multiply = (x: number, y: number): number => {
  return x * y;
};

console.log(add(5, 3));      // 8
console.log(multiply(4, 2)); // 8

// ============================================
// 2. Void & Never Return Types
// ============================================

function logMessage(msg: string): void {
  console.log("Log:", msg);
}

function throwError(message: string): never {
  throw new Error(message);
}

// ============================================
// 3. Optional (?) & Default Parameters
// ============================================

function greetUser(name: string, title?: string): string {
  return title ? `Hello, ${title} ${name}` : `Hello, ${name}`;
}

function calculatePrice(price: number, taxRate: number = 0.18): number {
  return price + price * taxRate;
}

console.log(greetUser("Rahul"));             // Hello, Rahul
console.log(greetUser("Rahul", "Mr."));      // Hello, Mr. Rahul
console.log(calculatePrice(1000));           // 1180
console.log(calculatePrice(1000, 0.05));     // 1050

// ============================================
// 4. Rest Parameters (...)
// ============================================

function sumAll(...numbers: number[]): number {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(sumAll(10, 20, 30, 40)); // 100

// ============================================
// 5. Function Type Alias (Callbacks)
// ============================================

type MathOperation = (a: number, b: number) => number;

const subtract: MathOperation = (a, b) => a - b;

function executeOperation(x: number, y: number, operation: MathOperation): number {
  return operation(x, y);
}

console.log(executeOperation(20, 8, subtract)); // 12
```

---

## 🧠 Explanation

- Parameter types go after each parameter name, and the return type goes after the closing parenthesis `): ReturnType`.
- `void` means the function does not return any value, while `never` means the function never finishes normally (e.g., throws an error or runs an infinite loop).
- Optional parameters (`?`) must always come **after** required parameters.
- Rest parameters (`...args: T[]`) allow passing any number of arguments of the same type.

---

## 💡 Key Interview Points

- Difference between `void` and `never` return types
- Can an optional parameter come before a required parameter? (No, it causes a compilation error)
- How does TypeScript infer return types if you don't write them explicitly?
- What is function overloading in TypeScript?

---

## 🔥 Bonus Challenges

1. Create a function `formatName(firstName: string, lastName?: string): string`
2. Write a function `createTags(category: string, ...tags: string[]): string` that joins all tags with commas
3. Define a function type `Formatter = (input: string) => string` and implement an uppercase formatter using it
