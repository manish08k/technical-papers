# What happens when an Error gets thrown inside .then() without .catch()?

When an error is thrown inside a `.then()` callback, the promise
returned by that `.then()` becomes rejected.

If there is no `.catch()` or other rejection handler, it results
in an unhandled promise rejection.

## Example

```js
Promise.resolve(10)
    .then((result) => {
        console.log(result);
        throw new Error("Something went wrong");
    })
    .then((result) => {
        console.log("Second then");
    });
```

Output:

```text
10
Error: Something went wrong
```

The second `.then()` is skipped because the previous promise
is rejected and there is no rejection handler.

## Behaviour in Browser and Node.js

- In browsers, an unhandled promise rejection is usually reported
  in the developer console.
- In Node.js, an unhandled promise rejection can terminate
  the process. This is the default behaviour in modern Node.js.

## How to Avoid It?

We can handle the error by adding `.catch()` to the promise chain.

```js
Promise.resolve(10)
    .then((result) => {
        throw new Error("Task failed");
    })
    .catch((error) => {
        console.log(error.message);
    });
```
