## 1. React.createElement
`React.createElement` is a fundamental function in the React library that is used to create React elements. 
* It takes three arguments `type`, `config`, and `children`
  * type: 
    * It represents the type of the element we want to create. 
    * It can be either `string`  or `reference` to a React component.
    * If we provide a string, it represents an HTML or DOM element (e.g., 'div', 'span', 'input') that we want to create.
    * If we provide a reference to a custom React component, it creates an instance of that component.
  * config: 
    * This is also called props, an object containing the properties (or props) and their values that we want to pass to the element or component.
    * An optional configuration `object` that may contain properties like ref, key, and other custom props.
    * E.g {id:'name'}, {classname: 'my-class}
  * children: 
    * The child elements or content that you want to nest within the created element.



* Inside the function, it initializes several variables for `props`, `key`, `ref`, `self`, and `source`.
* It checks if the config object is provided and processes it if it exists.
  * If a `ref` property exists in the `config` object, it assigns it to the ref variable.
  * If a `key` property exists in the `config` object, it converts it to a string and assigns it to the key variable.
  * It also extracts `__self` and `__source` properties if they exist in the config object.
  * Any other properties in the `config` object that are not reserved React props (like key and ref) are added to the props object.
* It handles the children argument. It can accept one or more child elements. 
  * If there's only one child, it assigns it to `props.children`. 
  * If there are multiple children, it creates an array (childArray) and assigns it to `props.children`. 
  * This array is used to hold multiple child elements.
* It checks if the type has default props (`type.defaultProps`). If default props exist, it merges them with the `props` object.
* It has some development mode checks `({ warnIfStringRefCannotBeAutoConverted }, { checkKeyStringCoercion })` to provide warnings in development environments.
* If key or ref exists, it sets up warning getters for these properties with the component's display name (if available).
* Finally, it returns a React element created using the ReactElement function. This React element encapsulates the type, key, ref, self, source, the current owner of the component, and the props object.

```js
function createElement(type, config, children) {
  // code
  return ReactElement(type, key, ref, self, source, ReactCurrentOwner.current, props);
}
```