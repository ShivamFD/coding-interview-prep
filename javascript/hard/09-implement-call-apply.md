# 📞 JavaScript: Implement Function.prototype.call & apply

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-call%20%26%20apply-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Interview%20Prep-success?style=for-the-badge)

---

## 📌 Overview

`call` and `apply` are methods available on all functions in JavaScript.  
They allow you to **borrow** a function and invoke it with a specific `this` context.

### Difference between call and apply:

| Method    | How arguments are passed                  |
|-----------|-------------------------------------------|
| `call`    | Arguments are passed individually         |
| `apply`   | Arguments are passed as an array          |

Both methods immediately invoke the function.

---

## 🎯 Problem Statement

Implement your own versions:

1. `Function.prototype.myCall`
2. `Function.prototype.myApply`

Requirements:
- Should allow setting the `this` context
- Should pass arguments correctly
- Should work even when `this` is `null` or `undefined` (default to global object)
- Should return the result of the function

---

## 💻 Solution

```js
// ============================================
// myCall Implementation
// ============================================
Function.prototype.myCall = function (context, ...args) {
  // If context is null or undefined, use global object
  context = context ?? globalThis;

  // Create a unique property on the context to avoid overwriting existing properties
  const uniqueKey = Symbol();
  context[uniqueKey] = this; // 'this' is the function we are calling

  // Execute the function
  const result = context[uniqueKey](...args);

  // Clean up
  delete context[uniqueKey];

  return result;
};

// ============================================
// myApply Implementation
// ============================================
Function.prototype.myApply = function (context, args = []) {
  context = context ?? globalThis;

  const uniqueKey = Symbol();
  context[uniqueKey] = this;

  // Apply expects an array of arguments
  const result = context[uniqueKey](...args);

  delete context[uniqueKey];

  return result;
};
```

---

### Example Usage

```js
const person = {
  fullName: function (greeting, punctuation) {
    return `${greeting}, I am ${this.firstName} ${this.lastName}${punctuation}`;
  }
};

const person1 = {
  firstName: "Rahul",
  lastName: "Sharma"
};

const person2 = {
  firstName: "Priya",
  lastName: "Patel"
};

// Using myCall
console.log(person.fullName.myCall(person1, "Hello", "!"));
// Hello, I am Rahul Sharma!

console.log(person.fullName.myCall(person2, "Hi", "."));
// Hi, I am Priya Patel.

// Using myApply
console.log(person.fullName.myApply(person1, ["Hello", "!"]));
// Hello, I am Rahul Sharma!

console.log(person.fullName.myApply(person2, ["Namaste", "!!"]));
// Namaste, I am Priya Patel!!
```

---

### Another Example

```js
function introduce(city, country) {
  return `I am ${this.name} from ${city}, ${country}`;
}

const user = { name: "Amit" };

console.log(introduce.myCall(user, "Delhi", "India"));
// I am Amit from Delhi, India

console.log(introduce.myApply(user, ["Mumbai", "India"]));
// I am Amit from Mumbai, India
```

---

## 🧠 Explanation

1. We attach the function temporarily to the given `context` object.
2. We use a `Symbol` as the key so we don’t accidentally overwrite an existing property.
3. We call the function with the provided arguments.
4. We delete the temporary property to clean up.
5. `myCall` accepts individual arguments using rest parameters.
6. `myApply` accepts an array of arguments.

This is the classic way to polyfill `call` and `apply`.

---

## 💡 Key Interview Points

- What is the difference between `call`, `apply`, and `bind`?
- Why do we use `Symbol()` as the key?
- What happens if we pass `null` or `undefined` as context?
- Does `call`/`apply` create a new function? (No – they invoke immediately)
- How does `bind` differ from these two methods?

---

## 🔥 Bonus Challenges

1. Implement `myBind` using `myCall` or `myApply`
2. Handle the case when the function is called as a constructor (`new`)
3. Write test cases for edge cases (null context, no arguments, etc.)
```
