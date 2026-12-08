# What are Web Browser APIs?

Web Browser APIs are built-in interfaces provided by the browser
that allow JavaScript to interact with the browser and perform
different operations.

They are not part of the core JavaScript language. They are
provided by the browser environment.

## Common Web Browser APIs

### 1. DOM API

Used to access and modify HTML elements.

```javascript
document.getElementById("heading").textContent = "Hello";
```

### 2. Timer API

Used to execute code after a delay or at regular intervals.

```javascript
setTimeout(() => {
    console.log("Hello");
}, 2000);
```

Other timer methods:

- setInterval()
- clearTimeout()
- clearInterval()

### 3. Fetch API

Used to make HTTP requests and retrieve data from servers.

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

### 4. Web Storage API

Used to store data in the browser.

```javascript
localStorage.setItem("name", "Manish");

console.log(localStorage.getItem("name"));
```

- localStorage: Stores data even after closing the browser.
- sessionStorage: Stores data for the current tab session.

### 5. Geolocation API

Used to get the user's geographical location with their permission.

```javascript
navigator.geolocation.getCurrentPosition((position) => {
    console.log(position.coords.latitude);
    console.log(position.coords.longitude);
});
```

### 6. Event API

Used to handle user interactions such as clicks and keyboard events.

```javascript
document.addEventListener("click", () => {
    console.log("Clicked");
});
```

## How Web APIs help asynchronous execution

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer completed");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Timer completed
```
