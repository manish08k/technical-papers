# How to do error handling when using Promises?

Error handling in promises is used to handle rejected promises
and errors that occur during asynchronous operations.

We can handle errors using `.catch()` or `try...catch` with
async/await.

## 1. Using .catch()

The `.catch()` method handles rejected promises and errors
thrown inside previous `.then()` callbacks.

```js
const promise = new Promise((resolve, reject) => {
    reject(new Error("Something went wrong"));
});

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

Output:

```text
Something went wrong
```

## 2. Error Handling in Promise Chaining

```js
Promise.resolve(10)
    .then((result) => {
        return result * 2;
    })
    .then((result) => {
        throw new Error("Invalid operation");
    })
    .catch((error) => {
        console.log(error.message);
    });
```

A single `.catch()` at the end can handle errors from all
previous steps in the chain.

## 3. Using async/await with try...catch

```js
async function getData() {
    try {
        const result = await Promise.reject(new Error("Request failed"));
        console.log(result);
    } catch (error) {
        console.log(error.message);
    }
}

getData();
```

Output:

```text
Request failed
```

## 4. Using finally()

The `.finally()` method is useful for cleanup operations,
regardless of whether the promise succeeds or fails.

```js
Promise.reject(new Error("Task failed"))
    .catch((error) => {
        console.log(error.message);
    })
    .finally(() => {
        console.log("Task completed");
    });
```
