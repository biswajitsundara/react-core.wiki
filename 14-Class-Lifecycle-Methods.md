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
## 3. componentDidMount (one component)
* `componentDidMount()` lifecycle method is called after a component has been rendered to the DOM.
* Here we perform tasks related to DOM manipulation, fetch data from an API.
* constructor called `->` render called `->` componentDidMount is called.
* First load the component then API call similar to `useEffect` in functional component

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

## 4. componentDidMount (Parent-Child)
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
## 5. componentDidMount (Parent-2Child)
* Lets say we have two children of the same component
* We are creating two instances of the same class. Though the class names are same but they are two separate instances.
* The execution flow will be 
> * Parent constructor
> * Parent Render
> * ChildClass constructor Biswajit
> * ChildClass render Biswajit
> * ChildClass constructor Priyanka
> * ChildClass render Priyanka
> * ChildClass didMount Biswajit
> * ChildClass didMount Priyanka
> * Parent didMount
* We will observe it starts rendering the second component before calling the didMount for the first component.
* The reason is, the render phase is batched together for child components.
* why react batches the render? because in the commit phase we need to update the DOM and it's expensive operation
* So all the child component renders are batched before it moves to commit phase.
* Please find more updates here - https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/
```js
import React from "react";
import MyComponent from "./MyComponent";

class Parent extends React.Component {
  constructor() {
    super();
    console.log("Constructor Called From Parent");
  }

  componentDidMount() {
    console.log("Component did mount called from Parent");
  }

  render() {
    console.log("Render Called From Parent");
    return (
      <>
        <MyComponent name="Biswajit" />
        <MyComponent name="Priyanka" />
      </>
    );
  }
}

export default Parent;
```

## 6. componentDidMount (Parent-2Child with states)
Lets see how the states work with two children under a parent.
* So even though we are using two times the same children
* They are two different instances and the states will work separately.
* If we increase the counter in one component, it won't impact another.
```js
import React from "react";

class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0,
    };
    console.log("Constructor Called For" + this.props.name);
  }

  componentDidMount() {
    console.log("Component did mount called For " + this.props.name);
  }

  render() {
    console.log("Render Called For " + this.props.name);
    return (
      <>
        <h1>{this.state.count}</h1>
        <h2>{this.props.name}</h2>
        <button
          onClick={() => {
            this.setState({ count: this.state.count + 1 });
          }}
        >
          Count
        </button>
      </>
    );
  }
}

export default MyComponent;
```
```js
import MyComponent from "./MyComponent";

const MyApp = () => {
  return (
    <>
      <MyComponent name={"Biswajit"} />
      <MyComponent name={"Priyanka"} />
    </>
  );
};

export default MyApp;
```

