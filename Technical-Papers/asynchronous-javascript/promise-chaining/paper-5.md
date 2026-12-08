# What happens when an Error gets thrown inside .then()?

When an error is thrown inside a `.then()` callback, the promise
returned by that `.then()` becomes rejected.

The remaining `.then()` success callbacks are skipped, and the
error is passed to the next `.catch()` in the promise chain.

## Example

```js
Promise.resolve(10)
    .then((result) => {
        console.log(result);
        throw new Error("Something went wrong");
    })
    .then((result) => {
        console.log("Second then");
    })
    .catch((error) => {
        console.log(error.message);
    });
```

Output:

```text
10
Something went wrong
```

Here, the second `.then()` is skipped because an error is thrown
inside the first `.then()`.

## Continuing after .catch()

```js
Promise.resolve(10)
    .then((result) => {
        throw new Error("Task failed");
    })
    .catch((error) => {
        console.log(error.message);
        return 20;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
Task failed
20
```

Once `.catch()` handles the error and returns a value, the
promise chain continues normally.

