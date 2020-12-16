Welcome to the comfey wiki!

Comfey is a tiny data-binding library inspired by React hook useState. Comfey helps you manage states in your vanilla JavaScript project. States helps you keep your JavaScript code uncluttered and manageable.

Traditionally or even today, if we are developing features using vanilla Javascript, we follow an event-based, imperative approach. 
Typical flow follows following pattern:
1. Listen to an event
2. Do action (May have some calculation/variable changes etc)
3. Update DOM 

```js
OnDocReady: hideMenu();
OnBurgerClick: showMenu();
OnMenuItemClick:
  hideRootMenu();
  showSubMenu();
  hideLanguageSwitcher();
  appendMenuTitle(current);
  hideFooterMenu();
OnBackClick:
  hideMenuTitle();
  showLanguageSwitcher();
  showRootMenu();
  showFooterMenu();
OnCloseClick: hideMenu();
``` 

## Table of Content

* [Features](Features)
* [Installation](Installation)
* [Initialize component](Initialize-component)
* [Initialize state](Initialize-state) 
* [Watch a state](Watch-a-state)
* [Handling multiple apps](Handling-multiple-apps)
* [Templating](Templating)
  * Bind state value to an element
  * Visibility
  * Class
  * Bind attributes
* [Examples](examples)
  * Counter Example
  * Counter - CodeSandbox
  * Comfey - Pokemon buddy game
  * Multi level navigation