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

## 2. Dealing with Props
To access props inside the class component we need to use `this.props`
* The `this.props` is accessible anywhere in the class.
* All the props will be combined and passed to the child as an object
* If we print `this.props` using console log, it will print an object with keys as name, age and their values
* We can destructure the values also `const {name, age} = this.props;`
* We don't need constructor(props) and super(props) unless we need to initialize the state.
* React will automatically create a default constructor during run time and make it work.
```js
import React, { Component } from "react";

class MyComponent extends Component {
  render() {
    return (
      <>
        <h1>name: {this.props.name}</h1>
        <p>age: {this.props.age}</p>
      </>
    );
  }
}

export default MyComponent;
```
```js
import MyComponent from "./MyComponent";

const MyApp = () => {
  return <MyComponent name={"Biswajit"} age={"37"}/>
};

export default MyApp;
```

## 3. Props with constructor
* When there's a state variable in the component, then we will have to use construuctor
* We can get the props from the parent component in the constructor function
* We must call `super(props)` to ensure that the base Component class is properly initialized.
```js
import React, { Component } from "react";

class MyComponent extends Component {
  constructor(props) {
    super(props);
    //state variables
    console.log(props);
  }
  render() {
    const { name, age } = this.props;
    return (
      <>
        <h1>name: {name}</h1>
        <p>age: {this.props.age}</p>
      </>
    );
  }
}

export default MyComponent;
```

## 4. States
* In class components, the `state` is a JavaScript object that represents the internal data of a component.
* State allows a class component to store and manage data that can change over time
* When the state data changes, React re-renders the component to reflect those changes in the UI. 
* We need to initialize the state in the `constructor`
* We can access the state using `this.state.propertyName`
* To update the state, we can not directly modify `this.state`
* Weshould use the `setState` method provided by React
* setState accepts an object that represents the new state values you want to set. 
* React will then merge this new state with the existing state and trigger a re-render.
```js
import React, { Component } from "react";

class MyComponent extends Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }
  render() {
    const { name, age } = this.props;
    return (
      <>
        <h1>{this.state.count}</h1>
        <button
          onClick={() => {
            this.setState({ count: this.state.count+ 1 });
          }}
        >+</button>
        <h1>name: {name}</h1>
        <p>age: {this.props.age}</p>
      </>
    );
  }
}

export default MyComponent;
```

## 5. More on States
* State is created when an instance of the class is created.
* We create state variable in the constructor
* We can destructure the state also `const {count} = this.state`
* All state variables to be declared at the `this.state`
```js
this.state{
  count: 0,
  count2: 1
}
```
* Never update state variables directly
```js
//This will not work
onClick={()=>{this.state.count = this.state.count+1}}
```
* If the `this.state` object has 10 state variables
* But we are passing only one variable using this.setState then only that value will be changed.
```js
//This will update only the count state, it won't update count2 state. 
onClick={() => {
   this.setState({ count: this.state.count+ 1 });
}}
```