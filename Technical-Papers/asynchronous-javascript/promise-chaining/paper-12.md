# Promise-based functions in JavaScript

JavaScript provides several built-in Promise methods to create,
combine and handle multiple promises.

## 1. Promise.resolve()

`Promise.resolve()` returns a promise that resolves to the given
value.

```js
const promise = Promise.resolve(100);

promise.then((result) => {
    console.log(result);
});
```

Output:

```text
100
```

It is useful when we want to convert a normal value into a promise.

## 2. Promise.reject()

`Promise.reject()` creates a rejected promise with the given reason.

```js
const promise = Promise.reject(new Error("Task failed"));

promise.catch((error) => {
    console.log(error.message);
});
```

Output:

```text
Task failed
```

It is useful when we want to return a rejected promise directly.

## 3. Promise.all()

`Promise.all()` waits for all the promises to be fulfilled.
If any one promise is rejected, it rejects.

```js
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3])
    .then((results) => console.log(results))
    .catch((error) => console.log(error));
```

Output:

```text
[10, 20, 30]
```

It is useful when all operations must succeed, such as fetching
data from multiple APIs.

## 4. Promise.allSettled()

`Promise.allSettled()` waits for all promises to settle, regardless
of whether they are fulfilled or rejected.

```js
const p1 = Promise.resolve(10);
const p2 = Promise.reject("Task failed");
const p3 = Promise.resolve(30);

Promise.allSettled([p1, p2, p3])
    .then((results) => console.log(results));
```

Output:

```text
[
    { status: "fulfilled", value: 10 },
    { status: "rejected", reason: "Task failed" },
    { status: "fulfilled", value: 30 }
]
```

It is useful when we need the result of every operation, even
if some operations fail.

## 5. Promise.any()

`Promise.any()` returns the result of the first promise that
gets fulfilled. It ignores rejected promises unless all fail.

```js
const p1 = Promise.reject("Task failed");
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.any([p1, p2, p3])
    .then((result) => console.log(result))
    .catch((error) => console.log(error));
```

Output:

```text
20
```

If all promises are rejected, it rejects with an `AggregateError`.

It is useful when we need at least one successful result from
multiple sources.

## 6. Promise.race()

`Promise.race()` returns the result of the first promise that
settles, whether it is fulfilled or rejected.

```js
const p1 = new Promise((resolve) => {
    setTimeout(() => resolve("First task"), 2000);
});

const p2 = new Promise((resolve) => {
    setTimeout(() => resolve("Second task"), 1000);
});

Promise.race([p1, p2])
    .then((result) => console.log(result))
    .catch((error) => console.log(error));
```

Output:

```text
Second task
```

It is useful for implementing timeouts or getting the fastest
response.
