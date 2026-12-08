# **What is Callback Hell in JavaScript?**

**Callback Hell** is a situation in JavaScript where multiple callbacks are nested inside one another. It usually happens when we perform several asynchronous operations one after another.

As the number of nested callbacks increases, the code becomes difficult to read, understand, debug, and maintain.

It is also called the **Pyramid of Doom** because the code starts looking like a pyramid.

## **Example**

```
getUser(function(user) {
    getOrders(user.id, function(orders) {
        getOrderDetails(orders[0].id, function(details) {
            getDeliveryStatus(details.id, function(status) {
                console.log(status);
            });
        });
    });
});
```

In this example:

1. First, we get the user details.
2. Then, we get the user's orders.
3. Next, we get the order details.
4. Finally, we get the delivery status.

Each callback is placed inside another callback. This makes the code complicated.

## **Why is Callback Hell a problem?**

- **Difficult to read:** Too many nested callbacks make the code confusing.
- **Hard to debug:** Finding errors becomes difficult.
- **Difficult to maintain:** Adding or changing code becomes complicated.
- **Poor code structure:** The code becomes deeply nested.

## **How to avoid Callback Hell?**

We can avoid callback hell using two methods:

### **1. Promises**

Promises help us write asynchronous code in a cleaner way using `.then()` and `.catch()`.

```
getUser()
    .then(user => getOrders(user.id))
    .then(orders => getOrderDetails(orders[0].id))
    .then(details => getDeliveryStatus(details.id))
    .then(status => console.log(status))
    .catch(error => console.log(error));
```

### **2. Async and Await**

Async and await make asynchronous code easier to read because it looks similar to normal step-by-step code.

```
async function showDeliveryStatus() {
    try {
        const user = await getUser();
        const orders = await getOrders(user.id);
        const details = await getOrderDetails(orders[0].id);
        const status = await getDeliveryStatus(details.id);

        console.log(status);
    } catch (error) {
        console.log(error);
    }
}
```
