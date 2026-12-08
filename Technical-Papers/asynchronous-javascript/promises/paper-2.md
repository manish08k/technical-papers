# How to create a new Promise?

A Promise in JavaScript is an object that represents the eventual
success or failure of an asynchronous operation.

We can create a promise using the `new Promise()` constructor.

## Syntax

```js
const promise = new Promise((resolve, reject) => {
    // Perform an operation
});
```

The Promise constructor takes a function called the executor function.
It receives two parameters:

- `resolve()` - called when the operation is successful.
- `reject()` - called when the operation fails.

## States of a Promise

A promise has three states:

- Pending: The operation is not completed yet.
- Fulfilled: The operation is completed successfully.
- Rejected: The operation has failed.

## Example

```js
const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});
```

## Handling a Promise

We can handle the result of a promise using `.then()`, `.catch()`
and `.finally()`.

```js
promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Operation completed");
    });
```

- `then()` handles the successful result.
- `catch()` handles errors or rejected promises.
- `finally()` executes regardless of success or failure.

## Promise with setTimeout

```js
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Task completed");
    }, 2000);
});

promise.then((result) => {
    console.log(result);
});

console.log("Task started");
```

Output:

```text
Task started
Task completed
```

Here, JavaScript continues executing the remaining code without
waiting for the asynchronous operation to complete.
