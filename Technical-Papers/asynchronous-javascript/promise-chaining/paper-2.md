# How to handle errors in a Promise chain using .catch()?

The `.catch()` method is used to handle errors or rejected promises
in a promise chain.

Instead of handling errors in every `.then()`, we can use a single
`.catch()` at the end of the chain.

## Example

```js
Promise.resolve(10)
    .then((result) => {
        return result * 2;
    })
    .then((result) => {
        throw new Error("Something went wrong");
    })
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

When an error occurs, the remaining `.then()` success handlers
are skipped and the control moves to `.catch()`.

## Handling a Rejected Promise

```js
const promise = new Promise((resolve, reject) => {
    reject(new Error("Request failed"));
});

promise.catch((error) => {
    console.log(error.message);
});
```

Output:

```text
Request failed
```

## Continuing the Chain after catch()

We can continue the promise chain after handling an error.

```js
Promise.reject(new Error("Task failed"))
    .catch((error) => {
        console.log(error.message);
        return 100;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
Task failed
100
```
