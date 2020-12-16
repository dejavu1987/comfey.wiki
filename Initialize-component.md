Instantiate `Comfey` - optionally passing a `DOMElement` as root of the component.
By default `document` will be used.

```js
import Comfey from 'comfey';
const myComponent = new Comfey(document.getElementById('my-component'));
```

The constructor also accepts the debug flag as the second argument.
```js
 const COMFEY_DEBUG = false;
 const app = new Comfey(context, COMFEY_DEBUG);
```

Setting debug flag ON will add a Comfey debugger to your screen that allows you to monitor your states.
![Comfey Debugger](https://user-images.githubusercontent.com/1720245/102349323-729c5800-3fa3-11eb-8de7-13ff5ed543a5.png)


***


Read more on [← How to install Comfey](installation) | [How to initialize Comfey State →](Initialize-state)