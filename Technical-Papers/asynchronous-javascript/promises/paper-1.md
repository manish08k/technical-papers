
# What is a Promise in JavaScript?

A Promise in JavaScript is an object that represents the result of an asynchronous operation.

In simple words, a Promise is used to handle operations that take some time to complete, such as fetching data from an API, reading files, or waiting for a response from a server.

Instead of waiting for the operation to finish, JavaScript continues executing the remaining code.

## States of a Promise

A Promise has three states:

1. **Pending:** The operation is still running.
2. **Fulfilled:** The operation completed successfully.
3. **Rejected:** The operation failed.

## Creating a Promise

We can create a Promise using the Promise constructor.

```javascript
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Operation completed successfully!");
    } else {
        reject("Something went wrong!");
    }
});
```

- `resolve()` is used when the operation is successful.
- `reject()` is used when the operation fails.

## Handling a Promise

We use three methods to handle Promises:

- `then()` – Executes when the Promise is fulfilled.
- `catch()` – Executes when the Promise is rejected.
- `finally()` – Executes whether the Promise is fulfilled or rejected.

### Example

```javascript
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Data received successfully!");
    } else {
        reject("Failed to receive data!");
    }
});

myPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Promise completed");
    });
```
