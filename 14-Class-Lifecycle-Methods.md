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