React component can be represented in the form of a class.
* This was the traditional way of creating components.
* With the introduction of React hooks in React 16.8 and later, functional components is the preferred way to create component.
* Functional components can achieve everything class components can do and are easier to understand and test.

## 1. Basic Example
* The class component extends to `React.Component`
* Make sure to import `React` so it recognizes React.Component
* render method returns the JSX that gets displayed on the UI

```js
import React from 'react';

class MyComponent extends React.Component {
  render() {
    return <h1>Hello World</h1>;
  }
}

export default MyComponent
```
* Some developers destructure the `React.Component` and write this way
```js
import React, {Component} from 'react';

class MyComponent extends Component {

}
```

## 2. Basic Example