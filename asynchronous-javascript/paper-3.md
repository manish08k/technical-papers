# Ways to make the code Asynchronous in JavaScript

JavaScript provides different ways to handle asynchronous operations
without blocking the main thread while waiting.

## 1. Callbacks

A callback is a function passed to another function that can be
executed later when an asynchronous operation completes.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Task completed");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Task completed
```

Using too many nested callbacks can make the code difficult to read.
This is called callback hell.

Not all callbacks are asynchronous. For example, callbacks used
in map() and filter() are synchronous.

## 2. Promises

A Promise represents the eventual completion or failure of an
asynchronous operation.

A Promise has three states:

- Pending: Operation is still running.
- Fulfilled: Operation completed successfully.
- Rejected: Operation failed.

```javascript
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Task completed");
    }, 2000);
});

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.error(error);
    });
```

Promises help avoid deeply nested callbacks and make error
handling easier.

## 3. Async and Await

Async and await provide a simpler way to work with Promises.

- async: Makes a function always return a Promise.
- await: Pauses the execution of the async function until the
  Promise settles, without blocking the main thread.

```javascript
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data received");
        }, 2000);
    });
}

async function fetchData() {
    try {
        const result = await getData();
        console.log(result);
    } catch (error) {
        console.error(error);
    }
}

fetchData();
console.log("Other task");
```

Output:

```text
Other task
Data received
```

## 4. Asynchronous APIs

JavaScript runtimes provide APIs that support asynchronous operations.

Some examples are:

- setTimeout()
- setInterval()
- fetch()
- fs.readFile() in Node.js
- fs.promises.readFile() in Node.js

```javascript
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(data);
});

console.log("Reading file...");
```
