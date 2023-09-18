Props is the short form for `Properties` and it's used to pass data from one component to another
* Props make the component dynamic and reusable.
* Simple terms when we pass dynamic data to component, it's called props

## 1. Passing Props
* We can pass data from a parent component to a child component by adding attributes to the child component's JSX tag. 
* These attributes are called props.
```js
import ChildComponent from './ChildComponent';

const ParentComponent = () => {
  const data = "Hello World";
  return <ChildComponent message={data} />;
}

export default ParentComponent;
```

## 2. Receiving Props
In the child component we can access the props via `props` parameter.
```js
const ChildComponent = (props) => {
  return <h1>{props.message}</h1>;
};

export default ChildComponent;
```

## 3. Scenario Based
Let's say we have data of an employees that we want to display in card
* We can create a card component and pass the data to display on UI
* When props are passed react will convert it as an object and pass to the component
* We can look at the below example, if we print the `props` it will display an object
* In simple terms we can say `props` is an object containing the keys and values
```js
//Employees.js (Parent)
import Card from "./Card";

const Employees = () => {
  return (
    <>
      <Card name="Biswajit" email="bis@123" phone="9566040760" />
    </>
  );
};

export default Employees;
```
```js
//Card.js (child)
const Card = (props) => {
  console.log(props);
  return (
    <div className="card">
      <h1>{props.name}</h1>
      <p>{props.email}</p>
      <p>{props.phone}</p>
    </div>
  );
};

export default Card;
```
## 4. Destructuring
We can destructure the properties to access it directly.
* This is not a react concept, destructuring is a javascript concept.
* We can destructure on the fly, means unpacking in the function arguments.
```js
//
const Card = ({ name, email, phone }) => {
  return (
    <div className="card">
      <h1>{name}</h1>
      <p>{email}</p>
      <p>{phone}</p>
    </div>
  );
};
```
* Or we can destructure within the function `{name, email, phone} = props;`

## 5. Destructuring Object
```js
//Parent.js
const Employees = () => {
  const empDetails = {
    name: "Biswajit",
    email: "bis@123",
    phone: "9566040760",
  };

  return <Card details={empDetails} />;
};
```
```js
//child.js
const Card = ({ details }) => {
  return (
    <div className="card">
      <h1>{details.name}</h1>
    </div>
  );
};
```
* We can destructure upto the individual elements `const Card = ({ details: { name, email, phone } })`

## 6. Props are Immutable
* Props are readonly
* We cannot directly modify the values of props within a component. 
* This will display the name `Biswajit` only
```js
//Parent
const Employees = () => {
  return (
    <>
      <Card name="Biswajit" email="bis@123" phone="9566040760" />
    </>
  );
};

//Child
import "./Card.css";

const Card = (props) => {

  props.name = "Harry";

  return (
    <div className="card">
      <h1>{props.name}</h1>
    </div>
  );
};

export default Card;
```
* In the child component Card, we are attempting to modify the name prop, which is not allowed in React.
* React enforces the immutability of props to maintain a predictable and unidirectional data flow. 
* If we want to pass a different value then we need to pass that value from the parent component to the child component.

## 7. Props are Immutable (with states)
Let's see if the props remain immutable with state variables also.
* For example, we pass a state variable as props from parent to child.
* Now if the state variable changes in the parent component, the props will change and it will reflect in the child component.
* This is not considered changing the props value. As we are changing it in the parent not in the child.
* So this is allowed and update reflects.

```js
// ParentComponent.js
import React, { useState } from "react";
import ChildComponent from "./ChildComponent";

function ParentComponent() {
  const [message, setMessage] = useState("Hello from Parent");

  const changeMessage = () => {
    setMessage("Updated Message from Parent");
  };

  return (
    <div>
      <p>{message}</p>
      <button onClick={changeMessage}>Change Message</button>
      <ChildComponent message={message} />
    </div>
  );
}

export default ParentComponent;

// ChildComponent.js
import React from 'react';

function ChildComponent(props) {
  return (
    <div>
      <p>Message in Child: {props.message}</p>
    </div>
  );
}

export default ChildComponent;
```



