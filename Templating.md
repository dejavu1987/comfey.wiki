## Bind state value to an element

Use `data-bind` attribute with stateName as its value to bind the `innerHTML` of the element to the state's value.

## Visibility

- `data-bind-visible`
- `data-bind-hidden`

Bind visible and hidden accepts value to compare.

Example

`data-bind-visible="numberStatus::medium"`

means the element will be visible if the state `numberStatus` is set to `medium` value.

## Class

- `data-bind-class`

Bind class accepts value to compare, but will not interpolate the bound value as a classname.

Example

`data-bind-class="currentPage::active::home"`

means the element will get active class if the state `currentPage` is set to `home` value.

[More bind-class DEMOs](./demo/bind-class/index.html)

## Bind attributes 

You can bind an attribute to a state's value w/ `data-bind-attr`. Data bind attributes can take values delimited by `::` which will make each delimited string an argument. The argument pattern looks like

`<state>::<dynamic-attr>::<value>`

Example:

`data-bind-attr="count::style::font-size: $rem"`

means, a dynamic attribute will be added to the HTML element when the state `count` has a value, the attribute added will be `style` attribute and the value for the style attribute will be

`font-size: <StateValue>rem`

***

Read more on [← Handling multiple apps in Comfey](Handling-multiple-apps) | [Comfey Examples](Examples)