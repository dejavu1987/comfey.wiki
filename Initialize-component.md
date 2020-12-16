Instantiate `Comfey` - optionally passing a `DOMElement` as root of the component.
By default `document` will be used.

```js
import Comfey from 'comfey';
const myComponent = new Comfey(document.getElementById('my-component'));
```

The constructor also accepts the debug flag as the second argument.
```
 const COMFEY_DEBUG = false;
 const app = new Comfey(context, COMFEY_DEBUG);
```