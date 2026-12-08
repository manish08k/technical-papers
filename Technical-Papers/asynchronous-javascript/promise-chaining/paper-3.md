# Finally block in a Promise chain

The `.finally()` method is used to execute code after a promise
is settled, regardless of whether it is fulfilled or rejected.

It is mainly used for cleanup operations such as closing a
connection, releasing resources or hiding a loading indicator.

## Syntax

```js
promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    })
    .finally(() => {
        console.log("Execution completed");
    });
```

## Example with a Fulfilled Promise

```js
Promise.resolve("Task successful")
    .then((result) => {
        console.log(result);
    })
    .finally(() => {
        console.log("Task finished");
    });
```

Output:

```text
Task successful
Task finished
```

## Example with a Rejected Promise

```js
Promise.reject(new Error("Task failed"))
    .catch((error) => {
        console.log(error.message);
    })
    .finally(() => {
        console.log("Task finished");
    });
```

Output:

```text
Task failed
Task finished
```

## Practical Example

```js
console.log("Loading started");

fetch("https://jsonplaceholder.typicode.com/users")
    .then((response) => response.json())
    .then((data) => console.log(data))
    .catch((error) => console.log(error))
    .finally(() => {
        console.log("Loading stopped");
    });
```

Whether the request succeeds or fails, the loading operation
will be stopped.
