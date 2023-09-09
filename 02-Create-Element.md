# 1. React.createElement
`React.createElement` is a fundamental function in the React library that is used to create React elements. 

### i. Inputs
It takes three arguments `type`, `config`, and `children`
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

### ii. Example
* `div` is the type argument, indicating that we want to create an HTML `<div>` element.
* `{ className: 'my-class' }` is the props argument, specifying the `className` property with the value `'my-class'`.
* `'Hello, React!'` is the children argument, representing the content inside the `<div>` element.
```js
const element = React.createElement('div', { className: 'my-class' }, 'Hello, React!');
```

### iii. The Javascript Object (that's returned)
The `React.createElement` function returns a `JavaScript object` representing the React element
* which can then be used in the React application to build and update the virtual DOM.
* The JavaScript object created by `React.createElement` for the above code would look like this
```js
const element = {
  $$typeof: Symbol.for('react.element'), // A special symbol representing a React element
  type: 'div',                            // The type of the element ('div' in this case)
  key: null,                               // Key (null in this case)
  ref: null,                               // Ref (null in this case)
  props: {
    className: 'my-class',                // Props (specified in the second argument)
    children: 'Hello, React!'             // Children (specified as the third argument)
  },
  _owner: null                            // The component responsible for creating this element
  _store: {validated: false}
  _source: null
  _self: null
};
```

# 2. Modern Approach 
The modern approach creating element is `JSX`
* Just imagine how messed up it will look to create a nested html code using React.createElement
* So the React.createElement is not used directly & JSX syntax is used.
* The JSX is transpiled to React.createElement by the build tool like `Babel`
```js
//JSX synatx
const element = <div className="my-class">Hello, React!</div>;
``` 
* Both approaches are same however JSX is more readable and convenient.
* Behind the scenes, JSX is transformed into React.createElement calls during the build process.

# 3. createElement (deep dive)
* The createElement takes three arguments `type`, `config`, and `children`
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
  var propName; // Reserved names are extracted

  var props = {};
  var key = null;
  var ref = null;
  var self = null;
  var source = null;

  if (config != null) {
    if (hasValidRef(config)) {
      ref = config.ref;

      {
        warnIfStringRefCannotBeAutoConverted(config);
      }
    }

    if (hasValidKey(config)) {
      {
        checkKeyStringCoercion(config.key);
      }

      key = "" + config.key;
    }

    self = config.__self === undefined ? null : config.__self;
    source = config.__source === undefined ? null : config.__source; // Remaining properties are added to a new props object

    for (propName in config) {
      if (
        hasOwnProperty.call(config, propName) &&
        !RESERVED_PROPS.hasOwnProperty(propName)
      ) {
        props[propName] = config[propName];
      }
    }
  } // Children can be more than one argument, and those are transferred onto
  // the newly allocated props object.

  var childrenLength = arguments.length - 2;

  if (childrenLength === 1) {
    props.children = children;
  } else if (childrenLength > 1) {
    var childArray = Array(childrenLength);

    for (var i = 0; i < childrenLength; i++) {
      childArray[i] = arguments[i + 2];
    }

    {
      if (Object.freeze) {
        Object.freeze(childArray);
      }
    }

    props.children = childArray;
  } // Resolve default props

  if (type && type.defaultProps) {
    var defaultProps = type.defaultProps;

    for (propName in defaultProps) {
      if (props[propName] === undefined) {
        props[propName] = defaultProps[propName];
      }
    }
  }

  {
    if (key || ref) {
      var displayName =
        typeof type === "function"
          ? type.displayName || type.name || "Unknown"
          : type;

      if (key) {
        defineKeyPropWarningGetter(props, displayName);
      }

      if (ref) {
        defineRefPropWarningGetter(props, displayName);
      }
    }
  }

  return ReactElement(
    type,
    key,
    ref,
    self,
    source,
    ReactCurrentOwner.current,
    props
  );
}
```

# 4. ReactElement

### i. Arguments
It takes several arguments:
* `type`: The type of the React element. This can be a string representing an HTML tag (e.g., 'div') or a reference to a React component.
* `key`: A key used to uniquely identify this element among its siblings.
* `ref`: A reference to the component or element, which can be used to interact with the actual DOM.
* `self`: A property (used in development mode) that represents the component that created this element.
* `source`: A property (used in development mode) that represents the source location of this element.
* `owner`: The component that is responsible for creating this element.
* `props`: An object containing the properties and values that should be passed to the element.

### ii. Element Object
Inside the function, it creates an object called element with several properties:

* `$$typeof`: 
    * A special property that uniquely identifies this object as a React element. 
    * It has a specific value (REACT_ELEMENT_TYPE) to differentiate it from regular JavaScript objects.
* type: The type argument passed to the function.
* key: The key argument passed to the function.
* ref: The ref argument passed to the function.
* props: The props argument passed to the function.
* _owner: The owner argument passed to the function.

### iii. Additional properties/configuration
Inside a development environment (indicated by the {} block with comments)
* additional properties and configurations are added to the element object for debugging and validation purposes:
* `_store`: An empty object used to store validation-related information.
* `_store.validated`: A flag that indicates whether the element has been validated. (set to false by default)
* `_self`: A property containing the self argument passed to the function.
* `_source`: A property containing the source argument passed to the function.

### iv. Making it Immutable
If the `Object.freeze` method is available in the environment
* It is used to freeze both the props object and the entire element object. 
* Freezing objects makes them `immutable`, which is useful for ensuring that React elements and their props cannot be modified accidentally.

```js
var ReactElement = function (type, key, ref, self, source, owner, props) {
  var element = {
    // This tag allows us to uniquely identify this as a React Element
    $$typeof: REACT_ELEMENT_TYPE,
    // Built-in properties that belong on the element
    type: type,
    key: key,
    ref: ref,
    props: props,
    // Record the component responsible for creating this element.
    _owner: owner,
  };

  {
    // The validation flag is currently mutative. We put it on
    // an external backing store so that we can freeze the whole object.
    // This can be replaced with a WeakMap once they are implemented in
    // commonly used development environments.
    element._store = {}; // To make comparing ReactElements easier for testing purposes, we make
    // the validation flag non-enumerable (where possible, which should
    // include every environment we run tests in), so the test framework
    // ignores it.

    Object.defineProperty(element._store, "validated", {
      configurable: false,
      enumerable: false,
      writable: true,
      value: false,
    }); // self and source are DEV only properties.

    Object.defineProperty(element, "_self", {
      configurable: false,
      enumerable: false,
      writable: false,
      value: self,
    }); // Two elements created in two different places should be considered
    // equal for testing purposes and therefore we hide it from enumeration.

    Object.defineProperty(element, "_source", {
      configurable: false,
      enumerable: false,
      writable: false,
      value: source,
    });

    if (Object.freeze) {
      Object.freeze(element.props);
      Object.freeze(element);
    }
  }

  return element;
};
```
* Finally, the element object is returned. 
* This object represents a React element and will be used within the React framework to build and update the virtual DOM, 
* which ultimately gets rendered to the actual DOM in a React application.

# 5. Summary
Basically the JSX is transformed to React.createElement that returns a ReactElement in the form of Javascript object
```console
JSX ---> React.createElement  ---> ReactElement --> javascriptObject
```