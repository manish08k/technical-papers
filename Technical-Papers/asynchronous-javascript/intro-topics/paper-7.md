
# What is Inversion of Control (IoC) in Callbacks?

Inversion of Control (IoC) means giving control of a part of your program to another function or library.

In JavaScript callbacks, it happens when you pass a function as an argument to another function and let that function decide when to execute it.

Normally, we call a function when we want it to run. But with callbacks, we give the function to another function, and that function decides when to call it.

It is also explained by the phrase:

"Don't call us; we'll call you."

## Example

```javascript
function greet(name, callback) {
    console.log("Hello, " + name);
    callback();
}

function sayBye() {
    console.log("Goodbye!");
}

greet("Manish", sayBye);
```

**Output:**
```text
Hello, Manish
Goodbye!
```
means handing over the responsibility of executing a function to another function or library. The receiving function decides when the callback should run.
