Lifecycle methods are special methods that are automatically invoked at different points in the component's lifecycle.
* These methods allow you to perform specific tasks and respond to changes in the component's state or props.
* Life cycle methods are applicable only to React class components.

## 1. Execution Flow
* When a class component is called, it creates an instance of the class
* First constructor is called
* Then render is called.
```js
import React, { Component } from "react";

class MyComponent extends Component {
  constructor(props) {
    super(props);
    console.log("Constructor is called.");
  }
  render() {
    console.log("Render is called.");
    return <h1>{Hello}</h1>
  }
}

export default MyComponent;
```

## 2. Execution Flow (Parent-Child)
* Parent constructor
* Parent render
* Child constructor
* Child render
```js
import React from "react";

class Child extends React.Component{
    constructor(){
        super();
        console.log('Constructor Called From Child');
    }

    render(){
        console.log('Render Called From Child')
        return <h1>Child</h1>
    }
}
export default Child
```
```js
import React from "react";
import Child from './Child';

class Parent extends React.Component{
    constructor(){
        super();
        console.log('Constructor Called From Parent');
    }

    render(){
        console.log('Render Called From Parent')
        return <Child />
    }
}

export default Parent
```
## 3. componentDidMount
* `componentDidMount()` lifecycle method is called after a component has been rendered to the DOM.
* Here we perform tasks related to DOM manipulation, fetch data from an API.
* constructor called `->` render called `->` componentDidMount is called.
* First load the component then API call similar to `useEffect` in functional component

#### One component 
```js
import React from "react";

class MyComponent extends React.Component {
  constructor() {
    super();
    console.log("Constructor Called");
  }

  componentDidMount() {
    console.log("Component did mount called");
  }

  render() {
    console.log("Render Called");
    return <h1>Component</h1>;
  }
}

export default MyComponent;
```
#### Parent-Child
* The execution flow goes as below.
> * parent constructor
> * parent render
> * child constructor
> * child render
> * child did mount
> * parent did mount
```js
import React from "react";

class MyComponent extends React.Component {
  constructor() {
    super();
    console.log("Constructor Called From Child");
  }

  componentDidMount() {
    console.log("Component did mount called From Child");
  }

  render() {
    console.log("Render Called From Child");
    return <h1>Child</h1>;
  }
}

export default MyComponent;
``` 
```js
import React from "react";
import MyComponent from "./MyComponent";

class Parent extends React.Component{
    constructor(){
        super();
        console.log('Constructor Called From Parent');
    }

    componentDidMount(){
        console.log('Component did mount called from Parent');
    }

    render(){
        console.log('Render Called From Parent')
        return <MyComponent />
    }
}

export default Parent
```