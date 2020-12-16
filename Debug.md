To enable Comfey Debugger.
Initialize the app with the debug flag as the second argument.

```js
 const COMFEY_DEBUG = false;
 const app = new Comfey(context, COMFEY_DEBUG);
```
Setting debug flag ON will add a Comfey debugger to your screen that allows you to monitor your states.
You can drag the debugger layer around, or resize if you need.

### Styling
To get the styles you will have to use css from CDN. Add following to your HTML.
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/comfey@1.5.1/comfey.css">
```

## Screenshot
![Comfey Debugger](https://user-images.githubusercontent.com/1720245/102349323-729c5800-3fa3-11eb-8de7-13ff5ed543a5.png)

***

Read more on [← Handling multiple apps in Comfey](Handling-multiple-apps) | [Comfey Examples](Examples)