Use `.useState()` method to initialize a state, `useState()` accepts 3 parameters.
Returns getter and setter functions

```js
/**
 *
 * @param {string} state name of the state
 * @param {any} initialVal initial value
 * @param {function} watcher watcher function that will be called everytime the value of the state changes
 *
 * @returns {Array<[function, function]>} getterFunction and SetterFunction
 */
```

Example:

```js
const [count, setCount] = app.useState('count', 3, countWatcher);
```

In the above example `count` is a getter function which you can call to get the current state of count.
```js
const currentCount = count();
```

***


Read more about [← How to initialize a Comfey Component](Initialize-component) | [Comfey state Watchers →](Watch-a-state)