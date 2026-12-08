# Why must .catch() be placed towards the end of the Promise chain?

The `.catch()` method is usually placed at the end of a promise
chain because it can handle errors from all the previous steps.

If `.catch()` is placed in the middle, it cannot handle errors
that occur in the later `.then()` callbacks.

## Example: catch() at the end

```js
Promise.resolve(10)
    .then((result) => {
        return result * 2;
    })
    .then((result) => {
        throw new Error("Task failed");
    })
    .catch((error) => {
        console.log(error.message);
    });
```

Output:

```text
Task failed
```

Here, `.catch()` can handle errors from both `.then()` callbacks.

## Example: catch() in the middle

```js
Promise.resolve(10)
    .then((result) => {
        return result * 2;
    })
    .catch((error) => {
        console.log(error.message);
    })
    .then((result) => {
        throw new Error("Task failed");
    });
```

Here, `.catch()` cannot handle the error thrown in the last
`.then()` because it appears before that operation in the chain.

This results in an unhandled promise rejection.
