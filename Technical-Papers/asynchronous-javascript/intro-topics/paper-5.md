
# Event Loop in JavaScript

The event loop is the mechanism JavaScript uses to handle tasks without blocking the main thread. It helps JavaScript manage things that take time, such as timers, API requests, and user interactions.

JavaScript normally runs one task at a time. It uses a call stack to keep track of the code that is currently running. When an asynchronous task is started, JavaScript can arrange for its callback to run later instead of waiting for it to finish.

## How does it work?

The event loop works with a few important parts:

- **Call Stack:** Runs JavaScript code one function at a time.
- **Web APIs:** The browser handles features such as setTimeout, event listeners, and network requests outside the call stack.
- **Callback Queue:** Holds callbacks that are ready to run.
- **Microtask Queue:** Holds callbacks such as promise handlers.
- **Event Loop:** Checks whether the call stack is empty. If it is, the event loop schedules the next waiting callback.

In simple terms, the event loop keeps checking whether JavaScript has finished its current work. When the call stack is empty, it allows waiting callbacks to run.

## Example

```javascript
console.log("First");

setTimeout(() => {
  console.log("Second");
}, 0);

console.log("Third");
```

**Output:**
```text
First
Third
Second
```

Even though the timer is set to 0 milliseconds, its callback does not run immediately. JavaScript first finishes the normal synchronous code. After the call stack becomes empty, the event loop allows the timer callback to run.

## Microtasks and Macrotasks

JavaScript handles different kinds of queued work:

- **Microtasks:** Promise callbacks, such as .then() and .catch().
- **Macrotasks:** Timer callbacks, DOM events, and other scheduled tasks.

After the current synchronous code finishes, JavaScript processes the microtask queue before moving on to the next task.

### Example with a Promise

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

**Output:**
```text
Start
End
Promise
Timer
```

The promise callback runs before the timer callback because promise handlers are placed in the microtask queue, which is processed before the next task.
