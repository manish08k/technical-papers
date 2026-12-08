# How to chain Promises using .then()?

Promise chaining is a way of executing multiple operations in
sequence using `.then()`.

Every `.then()` returns a new promise, which allows us to attach
another `.then()` to it.

## Example

```js
const promise = Promise.resolve(10);

promise
    .then((result) => {
        return result * 2;
    })
    .then((result) => {
        return result + 5;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
25
```

The result returned by each `.then()` is passed to the next `.then()`.

## Chaining Asynchronous Operations

```js
function getNumber() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve(10);
        }, 1000);
    });
}

getNumber()
    .then((result) => {
        return getNumber().then((number) => result + number);
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
20
```

If a `.then()` returns a promise, the next `.then()` waits for
that promise to be fulfilled.

## Error Handling

```js
Promise.resolve(10)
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

If an error occurs, the remaining success handlers are skipped
until a rejection handler is found.
