# How to consume multiple Promises by chaining?

We can consume multiple promises in sequence by returning a
promise from each `.then()` callback.

The next `.then()` waits until the returned promise is fulfilled
and receives its result.

## Example

```js
function firstTask() {
    return Promise.resolve("First task completed");
}

function secondTask() {
    return Promise.resolve("Second task completed");
}

function thirdTask() {
    return Promise.resolve("Third task completed");
}

firstTask()
    .then((result) => {
        console.log(result);
        return secondTask();
    })
    .then((result) => {
        console.log(result);
        return thirdTask();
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
First task completed
Second task completed
Third task completed
```

Here, each task starts only after the previous promise is fulfilled.

## Passing Results Between Promises

```js
Promise.resolve(10)
    .then((result) => {
        return Promise.resolve(result * 2);
    })
    .then((result) => {
        return Promise.resolve(result + 5);
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
25
```
