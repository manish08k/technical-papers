# How to consume an existing Promise?

Consuming a promise means handling its result after the asynchronous
operation is completed.

We can consume an existing promise in two ways:

- Using `.then()`, `.catch()` and `.finally()`
- Using `async` and `await`

## 1. Using then(), catch() and finally()

```js
const promise = Promise.resolve("Task completed");

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Execution finished");
    });
```

Output:

```text
Task completed
Execution finished
```

- `then()` handles the successful result.
- `catch()` handles the rejected promise.
- `finally()` executes whether the promise is fulfilled or rejected.

## 2. Using async and await

The `await` keyword waits for a promise to settle before continuing
the execution of the async function.

```js
const promise = Promise.resolve("Task completed");

async function getResult() {
    try {
        const result = await promise;
        console.log(result);
    } catch (error) {
        console.log(error);
    } finally {
        console.log("Execution finished");
    }
}

getResult();
```

Output:

```text
Task completed
Execution finished
```

Here, `try` handles the successful result and `catch` handles
the error if the promise is rejected.
