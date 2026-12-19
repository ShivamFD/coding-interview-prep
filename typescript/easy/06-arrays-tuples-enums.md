# 🟦 TypeScript: Arrays, Tuples & Enums

![TypeScript](https://shields.io)
![Difficulty](https://shields.io)
![Topic](https://shields.io)
![Category](https://shields.io)

---

## 📌 Overview

### Typed Arrays
In TypeScript, **Arrays** hold multiple values of a specific type, preventing accidental mixing of incompatible data types.

### Tuples & Enums
- **Tuple**: A fixed-length array where each element at a specific index has a known, fixed type.
- **Enum (Enumeration)**: A feature that defines a set of named constants (numeric or string-based) to make code more readable and less error-prone.

---

## 🎯 Problem Statement

Practice the following:

1. Declare strongly-typed arrays using `T[]` and `Array<T>` syntax
2. Create `readonly` arrays to prevent mutation
3. Define fixed-structure **Tuples** with optional elements
4. Use numeric and string **Enums** in practical scenarios

---

## 💻 Solution

```ts
// ============================================
// 1. Typed Arrays (Two Syntaxes)
// ============================================

let numbers: number[] =;
let skills: Array<string> = ["HTML", "CSS", "TypeScript"];

numbers.push(50);
// numbers.push("60"); // Error: Argument of type 'string' is not assignable to 'number'

// ============================================
// 2. Readonly Arrays
// ============================================

const fixedScores: readonly number[] =;
// fixedScores.push(100); // Error: Property 'push' does not exist on type 'readonly number[]'

// ============================================
// 3. Tuples (Fixed Length & Order)
// ============================================

let userTuple: [number, string, boolean];
userTuple = [101, "Rahul", true];
// userTuple = ["Rahul", 101, true]; // Error: Wrong order of types

// Tuple with Optional Element
type RGBColor = [number, number, number, number?];
const red: RGBColor =;
const transparentRed: RGBColor = [255, 0, 0, 0.5];

// ============================================
// 4. Numeric & String Enums
// ============================================

enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
  Cancelled = "CANCELLED"
}

enum HttpStatus {
  OK = 200,
  BadRequest = 400,
  Unauthorized = 401,
  NotFound = 404
}

// ============================================
// 5. Practical Example
// ============================================

type DeliveryPackage = {
  trackingId: string;
  coordinates: [number, number]; // [latitude, longitude]
  status: OrderStatus;
  responseCode: HttpStatus;
};

const parcel: DeliveryPackage = {
  trackingId: "TRK-9876",
  coordinates: [19.4239, 72.8205],
  status: OrderStatus.Shipped,
  responseCode: HttpStatus.OK
};

console.log(parcel);
```

---

## 🧠 Explanation

- `type[]` (like `number[]`) and `Array<type>` work identically; `type[]` is more commonly used for simple types.
- `readonly` arrays block methods like `.push()`, `.pop()`, and `.splice()`, ensuring immutability.
- **Tuples** enforce both the **number of elements** and the **exact type at each position** (useful for coordinates, key-value pairs, or React `useState` return types).
- **String Enums** are preferred over numeric enums in production because they produce clear, readable values during debugging and API logging.

---

## 💡 Key Interview Points

- Difference between an Array and a Tuple in TypeScript
- What is the quirk with `.push()` on a Tuple in TypeScript? (TypeScript allows `.push()` on non-readonly tuples at runtime unless marked `readonly`)
- Numeric Enums vs String Enums vs Union Literal Types (`"PENDING" | "SHIPPED"`)
- What is `const enum` and how does it optimize compiled JavaScript?

---

## 🔥 Bonus Challenges

1. Create a `readonly` tuple `ApiEndpoint = readonly [string, "GET" | "POST"]` and assign `["/api/users", "GET"]` to it
2. Create a string enum `UserRole` with values `Admin`, `Editor`, and `Viewer`
3. Write a function `checkAccess(role: UserRole): boolean` that returns `true` only for `Admin` and `Editor`
