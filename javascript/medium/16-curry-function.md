# 🍛 JavaScript: Curry Function

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Curry-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

**Currying** is a technique of converting a function that takes multiple arguments into a sequence of functions, each taking a single argument.

### Example:
```js
// Normal function
function add(a, b, c) {
  return a + b + c;
}

// Curried version
const curriedAdd = curry(add);
curriedAdd(1)(2)(3); // 6
curriedAdd(1, 2)(3); // 6
curriedAdd(1)(2, 3); // 6
```

Currying is useful for:
- Partial application
- Creating reusable specialized functions
- Functional programming patterns

---

## 🎯 Problem Statement

Implement a `curry` function that:

1. Takes a function as input
2. Returns a curried version of that function
3. Allows arguments to be passed one by one or in groups
4. Executes the original function only when enough arguments are provided

---

## 💻 Solution

```js
function curry(fn) {
  return function curried(...args) {
    // If enough arguments are provided, execute the function
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }

    // Otherwise, return a new function that collects more arguments
    return function (...nextArgs) {
      return curried.apply(this, args.concat(nextArgs));
    };
  };
}
```

---

### Example 1: Simple Addition

```js
function add(a, b, c) {
  return a + b + c;
}

const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3));     // 6
console.log(curriedAdd(1, 2)(3));     // 6
console.log(curriedAdd(1)(2, 3));     // 6
console.log(curriedAdd(1, 2, 3));     // 6
```

---

### Example 2: Logging Function

```js
function log(level, message, timestamp) {
  return `[${level}] ${message} - ${timestamp}`;
}

const curriedLog = curry(log);

const infoLog = curriedLog("INFO");
const errorLog = curriedLog("ERROR");

console.log(infoLog("User logged in")(new Date().toISOString()));
console.log(errorLog("Something failed")(new Date().toISOString()));
```

---

### Example 3: Volume Calculator

```js
function volume(length, width, height) {
  return length * width * height;
}

const curriedVolume = curry(volume);

const volumeWithLength10 = curriedVolume(10);
const volumeWithLength10Width5 = volumeWithLength10(5);

console.log(volumeWithLength10Width5(2)); // 100
console.log(curriedVolume(3)(4)(5));      // 60
```

---

## 🧠 Explanation

1. `fn.length` tells us how many parameters the original function expects.
2. We collect arguments using rest parameters (`...args`).
3. If we have enough arguments → call the original function.
4. If not → return a new function that waits for more arguments.
5. We use `.apply(this, args)` to preserve the correct `this` context and pass all collected arguments.

This is a classic recursive-style currying implementation.

---

## 💡 Key Interview Points

- What is the difference between currying and partial application?
- How does `fn.length` work?
- Can we curry a function that uses rest parameters? (More complex)
- Real-world use cases of currying
- How would you implement infinite currying (like `add(1)(2)(3)(4)...()`)?

---

## 🔥 Bonus Challenges

1. Implement infinite currying (function keeps returning a function until called with no arguments)
2. Create a curried `filter` + `map` pipeline example
3. Write a version that supports placeholders (like lodash `_.curry`)
```
