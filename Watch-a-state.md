Watch gets `newValue`, `oldValue` and `name` of the state and is invoked everytime the state changes.

```js
function countWatcher(newVal, oldVal, stateName) {
  // Do something when value of count state changes
}
```

### Example

```js
function countWatcher(newVal, oldVal) {
	if (newVal > 100) {
		alert("The counter value has exceeded 100!");
	}

	if (newVal < 0) {
		alert("The counter value has gone negative!");
	}

	if (oldVal === 50 && newVal === 51) {
		alert("You are half way there.");
	}
}
```

***

Read more about [How to handle multiple Comfey Apps →](Handling-multiple-apps)