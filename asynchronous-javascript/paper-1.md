# How JS executes the code?

JavaScript executes code using a JavaScript engine. For example, Chrome and Node.js use the V8 engine.

JavaScript is single-threaded, which means it executes one piece of javaScript code at a time on its main thread.

## Execution Context

When JavaScript starts executing a program, it creates a Global Execution Context (GEC).

It has two phases:

- Memory creation phase: Memory is allocated for variables and functions.
- Code execution phase: Code is executed and values are assigned to variables.

```javascript
var a = 10;
var b = 20;

function add(x, y) {
  return x + y;
}

var result = add(a, b);
console.log(result);
```

During the memory creation phase:

- a = undefined
- b = undefined
- add = function definition
- result = undefined

During the code execution phase:

- a = 10
- b = 20
- result = 30

Variables declared using let and const are also allocated memory but
remain uninitialized until their declarations are executed.

Whenever a function is called, a new Function Execution Context is
created. Once the function finishes execution, its context is removed.

## Call Stack

The call stack keeps track of function execution. It follows LIFO
(Last In, First Out).

```javascript
function greet() {
  console.log("Hello");
}

greet();
```

- Global Execution Context is added to the stack.
- greet() is called and added to the stack.
- console.log() executes.
- greet() is removed from the stack.
- Global Execution Context is removed after execution finishes.

## Asynchronous Execution

JavaScript uses runtime APIs, queues and the event loop to handle
asynchronous operations.

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

console.log("End");
```

Output:

```text
Start
End
Timer
```

Even though the timer is set to 0 milliseconds, the callback executes
after the synchronous code finishes.

## Event Loop

The event loop coordinates the execution of asynchronous callbacks
when the call stack is empty.

## Microtask Queue and Task Queue

- Microtask queue: Handles Promise callbacks and queueMicrotask().
- Task queue: Handles timer callbacks and events.

Microtasks are executed before the next task.

```javascript
console.log("Start");

setTimeout(() => console.log("Timer"), 0);

Promise.resolve().then(() => console.log("Promise"));

console.log("End");
```

Output:

```text
Start
End
Promise
Timer
```
