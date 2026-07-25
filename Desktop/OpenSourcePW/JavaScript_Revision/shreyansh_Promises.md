# JavaScript Promises – A Complete Guide

## Introduction

JavaScript is a **single-threaded** programming language, meaning it executes one task at a time. However, many operations such as fetching data from a server, reading files, or waiting for a timer take time to complete. If JavaScript waited for these operations to finish before executing the next line of code, the application would become slow and unresponsive.

To solve this problem, JavaScript provides **Promises**, a modern way to handle asynchronous operations. Promises make asynchronous code easier to read, maintain, and debug compared to traditional callback functions.

---

# What is a Promise?

A **Promise** is an object that represents the eventual completion or failure of an asynchronous operation.

Think of it as a **promise in real life**.

Imagine your friend promises to return your book tomorrow.

There are three possibilities:

- Your friend returns the book → Promise fulfilled.
- Your friend loses the book → Promise rejected.
- Tomorrow hasn't arrived yet → Promise is pending.

Similarly, in JavaScript, a Promise represents a value that may not be available immediately but will be available in the future.

---

# Why Do We Need Promises?

Before Promises, JavaScript mainly used **callbacks** to handle asynchronous operations.

Example:

```javascript
loginUser(function(user) {
    getProfile(user, function(profile) {
        getPosts(profile, function(posts) {
            console.log(posts);
        });
    });
});