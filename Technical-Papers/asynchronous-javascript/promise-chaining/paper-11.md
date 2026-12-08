# How to promisify an asynchronous callback-based function?

Promisification is the process of converting a callback-based
function into a function that returns a promise.

This allows us to use `.then()`, `.catch()` and `async/await`
instead of callbacks.

## 1. Promisifying setTimeout

Normal callback-based approach:

```js
setTimeout(() => {
    console.log("Task completed");
}, 2000);
```

Promise-based approach:

```js
function delay(ms) {
    return new Promise((resolve) => {
        setTimeout(resolve, ms);
    });
}

delay(2000).then(() => {
    console.log("Task completed");
});
```

Here, the promise is fulfilled after 2 seconds.

## 2. Promisifying fs.readFile

Normal callback-based approach:

```js
const fs = require("fs");

fs.readFile("sample.txt", "utf8", (error, data) => {
    if (error) {
        console.log(error);
        return;
    }

    console.log(data);
});
```

Promise-based approach:

```js
const fs = require("fs");

function readFile(path) {
    return new Promise((resolve, reject) => {
        fs.readFile(path, "utf8", (error, data) => {
            if (error) {
                reject(error);
            } else {
                resolve(data);
            }
        });
    });
}

readFile("sample.txt")
    .then((data) => console.log(data))
    .catch((error) => console.log(error.message));
```

If the file is read successfully, we call `resolve()`.
If an error occurs, we call `reject()`.

## 3. Using util.promisify()

Node.js provides a built-in method called `util.promisify()`
to convert standard error-first callback-based functions into
promise-based functions.

```js
const fs = require("fs");
const util = require("util");

const readFile = util.promisify(fs.readFile);

readFile("sample.txt", "utf8")
    .then((data) => console.log(data))
    .catch((error) => console.log(error.message));
```

## 4. Using Built-in Promise APIs

Node.js also provides promise-based versions of some functions,
so we don't always need to promisify them manually.

```js
const fs = require("fs/promises");

fs.readFile("sample.txt", "utf8")
    .then((data) => console.log(data))
    .catch((error) => console.log(error.message));
```

For setTimeout:

```js
const { setTimeout } = require("timers/promises");

setTimeout(2000).then(() => {
    console.log("Task completed");
});
```
