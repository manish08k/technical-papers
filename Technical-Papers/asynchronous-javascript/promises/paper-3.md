# Different states of a Promise

A Promise in JavaScript has three states: pending, fulfilled and rejected.

## 1. Pending

Pending is the initial state of a promise. It means the operation
is still in progress and has not succeeded or failed yet.

```js
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Task completed");
    }, 2000);
});

console.log(promise);
```

The promise remains pending until the timer completes.

## 2. Fulfilled

A promise becomes fulfilled when the operation is completed
successfully. We use `resolve()` to provide the result.

```js
const promise = new Promise((resolve, reject) => {
    resolve("Task successful");
});

promise.then((result) => {
    console.log(result);
});
```

Output:

```text
Task successful
```

## 3. Rejected

A promise becomes rejected when the operation fails.
We use `reject()` to provide the reason for failure.

```js
const promise = new Promise((resolve, reject) => {
    reject(new Error("Task failed"));
});

promise.catch((error) => {
    console.log(error.message);
});
```

Output:

```text
Task failed
```
