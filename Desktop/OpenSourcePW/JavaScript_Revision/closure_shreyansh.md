# JavaScript Closures – A Complete Guide

## Introduction

Closures are one of the most powerful and important concepts in JavaScript. They allow a function to remember and access variables from its outer scope even after the outer function has finished executing.

Closures are heavily used in modern JavaScript applications, including frameworks like React, Angular, and Vue. They are also one of the most commonly asked JavaScript interview topics.

---

# What is a Closure?

A **closure** is created when an inner function remembers the variables of its outer (enclosing) function, even after the outer function has returned.

In simple words:

> **A closure is a function bundled together with the variables from its lexical scope.**

---

# Why Do We Need Closures?

Closures help us to:

- Preserve data
- Create private variables
- Implement data hiding
- Build reusable functions
- Maintain state between function calls
- Avoid global variables

Without closures, many JavaScript features would be difficult to implement.

---

# Understanding Lexical Scope

Closures are based on **lexical scope**.

Lexical scope means that a function can access variables defined in its parent scope.

```javascript
let language = "JavaScript";

function greet() {
    console.log(language);
}

greet();
```

Output

```
JavaScript
```

Here, `greet()` accesses `language` from its outer scope.

---

# Basic Closure Example

```javascript
function outer() {

    let message = "Hello";

    function inner() {
        console.log(message);
    }

    return inner;
}

const greet = outer();

greet();
```

Output

```
Hello
```

---

# How Does This Work?

Execution Steps:

1. `outer()` is called.
2. Variable `message` is created.
3. `inner()` is returned.
4. Normally, `outer()` would finish execution.
5. But JavaScript keeps `message` alive because `inner()` still needs it.
6. Calling `greet()` prints `"Hello"`.

This preserved relationship is called a **closure**.

---

# Visual Representation

```
outer()
│
├── message = "Hello"
│
└── returns inner()
          │
          ▼
     remembers message
```

---

# Another Example

```javascript
function multiply(x) {

    return function(y) {
        return x * y;
    };

}

const double = multiply(2);

console.log(double(5));
```

Output

```
10
```

The inner function remembers the value of `x`.

---

# Closures Preserve State

```javascript
function counter() {

    let count = 0;

    return function() {
        count++;
        console.log(count);
    };

}

const increment = counter();

increment();
increment();
increment();
```

Output

```
1
2
3
```

Although `counter()` has already finished execution, the variable `count` is still available because of the closure.

---

# Data Privacy Using Closures

Closures help create private variables.

```javascript
function bankAccount() {

    let balance = 1000;

    return {

        deposit(amount) {
            balance += amount;
        },

        withdraw(amount) {
            balance -= amount;
        },

        getBalance() {
            return balance;
        }

    };

}

const account = bankAccount();

account.deposit(500);

console.log(account.getBalance());
```

Output

```
1500
```

The variable `balance` cannot be accessed directly from outside.

```javascript
console.log(account.balance);
```

Output

```
undefined
```

This is known as **data hiding**.

---

# Closures with setTimeout()

```javascript
function delayedMessage() {

    let message = "Welcome!";

    setTimeout(function() {
        console.log(message);
    }, 2000);

}

delayedMessage();
```

Output (after 2 seconds)

```
Welcome!
```

The callback function remembers `message`.

---

# Common Interview Example

```javascript
for (var i = 1; i <= 3; i++) {

    setTimeout(function() {
        console.log(i);
    }, 1000);

}
```

Output

```
4
4
4
```

Why?

Because `var` has function scope, and all callbacks share the same variable.

---

# Solution Using let

```javascript
for (let i = 1; i <= 3; i++) {

    setTimeout(function() {
        console.log(i);
    }, 1000);

}
```

Output

```
1
2
3
```

Each iteration gets its own block-scoped variable.

---

# Solution Using Closures

```javascript
for (var i = 1; i <= 3; i++) {

    (function(current) {

        setTimeout(function() {
            console.log(current);
        }, 1000);

    })(i);

}
```

Output

```
1
2
3
```

The Immediately Invoked Function Expression (IIFE) creates a new closure for each iteration.

---

# Real-World Use Cases

Closures are commonly used in:

- Event handlers
- Timers
- Callbacks
- Module pattern
- Function factories
- Memoization
- Data hiding
- React Hooks
- Currying
- Debouncing and throttling

---

# Advantages of Closures

- Preserve variables
- Enable private data
- Avoid global variables
- Improve code organization
- Maintain state
- Support higher-order functions
- Enable function factories

---

# Limitations of Closures

- Can consume extra memory if overused
- May retain objects longer than necessary
- Can make debugging harder in deeply nested code

---

# Closures vs Scope

| Scope | Closure |
|--------|----------|
| Defines where variables are accessible | Remembers variables after the outer function finishes |
| Created during code parsing | Created when a function is returned or retained |
| Temporary | Can persist as long as the function exists |

---

# Interview Questions

## What is a Closure?

A closure is a function that remembers variables from its lexical scope even after the outer function has finished executing.

---

## Why are Closures used?

Closures are used for:

- Data hiding
- Private variables
- Maintaining state
- Callbacks
- Function factories

---

## Can Closures cause memory leaks?

Yes. If closures unnecessarily retain large objects or references that are no longer needed, they can prevent garbage collection and increase memory usage.

---

## What is Lexical Scope?

Lexical scope means a function can access variables from the scope in which it was defined.

Closures rely on lexical scope.

---

## What is Data Hiding?

Data hiding means restricting direct access to internal variables.

Closures make this possible by exposing only selected functions while keeping variables private.

---

# Best Practices

- Use `let` and `const` instead of `var`.
- Keep closures simple and readable.
- Avoid storing unnecessary data inside closures.
- Release references when they are no longer needed.

---

# Summary

Closures are one of the core concepts of JavaScript. They allow functions to retain access to variables from their outer scope, making it possible to preserve state, create private variables, and build powerful abstractions. Understanding closures is essential for writing modern JavaScript and performing well in technical interviews.