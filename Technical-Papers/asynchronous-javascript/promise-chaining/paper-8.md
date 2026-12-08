# How to consume multiple Promises using Promise.all()?

`Promise.all()` is used to handle multiple promises concurrently.

It takes an array of promises and returns a single promise.
The returned promise is fulfilled when all the promises are
fulfilled. If any promise is rejected, it becomes rejected.

## Syntax

```js
Promise.all([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log(error);
    });
```

## Example

```js
const promise1 = Promise.resolve(10);
const promise2 = Promise.resolve(20);
const promise3 = Promise.resolve(30);

Promise.all([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    });
```

Output:

```text
[10, 20, 30]
```

The results are returned in the same order as the input promises,
regardless of their completion order.

## Handling Errors

```js
const promise1 = Promise.resolve(10);
const promise2 = Promise.reject(new Error("Task failed"));
const promise3 = Promise.resolve(30);

Promise.all([promise1, promise2, promise3])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

Output:

```text
Task failed
```

If any promise is rejected, `Promise.all()` immediately rejects.
However, the remaining operations are not automatically cancelled.
