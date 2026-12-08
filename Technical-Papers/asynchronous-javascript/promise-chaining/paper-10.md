# Why is error handling the most important part of using a Promise?

Promises are commonly used for asynchronous operations such as
API requests, database queries and reading files.

These operations may fail due to network issues, invalid data,
server errors or unavailable resources.

Without proper error handling, a rejected promise can result
in unexpected behaviour or even terminate the application.

## Example Without Error Handling

```js
const promise = Promise.reject(new Error("Network error"));

promise.then((result) => {
    console.log(result);
});
```

This results in an unhandled promise rejection because there
is no rejection handler.

## Example With Error Handling

```js
const promise = Promise.reject(new Error("Network error"));

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

Output:

```text
Network error
```

Here, the error is handled properly instead of being left unhandled.

## Why Error Handling Is Important

- Prevents unhandled promise rejections.
- Reduces unexpected application crashes.
- Helps identify and debug problems.
- Allows meaningful error messages to be displayed to users.
- Allows failed operations to be retried.
- Helps recover from failures using fallback values.
- Makes applications more reliable and maintainable.
