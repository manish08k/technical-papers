# Difference between Synchronous and Asynchronous

## Synchronous (Sync)

Synchronous code executes one operation at a time. The next operation
waits until the current operation is completed.

```javascript
console.log("Start");
console.log("Processing");
console.log("End");
```

Output:

```text
Start
Processing
End
```

If an operation takes a long time, it can block the execution of
the remaining code.

## Asynchronous (Async)

Asynchronous code allows other operations to continue executing
without waiting for an asynchronous operation to complete.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Processing");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Processing
```

Here, JavaScript does not wait for the timer to complete. It executes
the remaining code, and the callback runs later.

## Differences

- Sync executes operations sequentially.
- Async allows other operations to continue while waiting.
- Sync can block the main thread.
- Async avoids blocking the main thread while waiting for operations.
- Sync is useful for simple calculations and data processing.
- Async is useful for API calls, timers, database queries and file operations.

## Example in Node.js

Synchronous file reading:

```javascript
const fs = require("fs");

const data = fs.readFileSync("data.txt", "utf8");
console.log(data);
console.log("Done");
```

Asynchronous file reading:

```javascript
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(data);
});

console.log("Done");
```
