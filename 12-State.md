Let's say we have fruits displayed on the UI, if I click on filter button it should display only that fruit


## 1. The problem
* We will observe on clicking the button, data is filtered but its not displaying on the UI
```js
const StateDemo = () => {
  let fruits = [
    { name: "Apple", symbol: "🍏" },
    { name: "Mango", symbol: "🥭" },
    { name: "Banana", symbol: "🍌" },
  ];

  const filterHandler = () => {
    fruits = fruits.filter((fruit) => fruit.name === "Banana");
    console.log(fruits);
  };
  return (
    <div>
      {fruits.map((fruit, index) => (
        <h1 key={index}>{fruit.symbol}</h1>
      ))}
      <button onClick={filterHandler}>Only Banana</button>
    </div>
  );
};
```
## 2. Solution (State Variable)
* Since we need to update data on the UI. we need super power
* That's where hooks comes into picture, hooks are nothing but `utility` functions 
* Two important hooks we often use in React - `useState`, `useEffect`
* if it's a normal variable, the UI won't be updated
* if it's a state variable then UI will be updated. 
```js
import { useState } from "react";

const StateDemo = () => {
  let fruitsdata = [
    { name: "Apple", symbol: "🍏" },
    { name: "Mango", symbol: "🥭" },
    { name: "Banana", symbol: "🍌" },
  ];

  const [fruits, setFruits] = useState(fruitsdata);

  const filterHandler = () => {
    const filteredFruits = fruits.filter((fruit) => fruit.name === "Banana");
    setFruits(filteredFruits);
    console.log(filteredFruits);
  };
  return (
    <div>
      {fruits.map((fruit, index) => (
        <h1 key={index}>{fruit.symbol}</h1>
      ))}
      <button onClick={filterHandler}>Only Banana</button>
    </div>
  );
};

export default StateDemo;
```

## 3. useState
* The useState hook is used for state variables.
* The syntax is `const [listRestaurant] = useState([]);`
* `[]` is the default value
* Whenever react state variable changes, it re-renders the component.
* React keeps data layer in sync with UI layer, as soon as the data changes, it re-renders the UI
```js
const arr = useState(resList)
listOfRestaurants = arr[0]
setListOfRestaurants = arr[1]

or 
[listOfRestaurants, setListOfRestaurants] = arr;
```

## 4. Reconciliation Algorithm (React Fiber)
* Let's say we have 7 items on screen & when we click filter button only 3 items display
* So how react works internally
* It uses Virtual DOM to reconcile effectively.
* Virtual dom is a representation of the actual DOM
* Virtual DOM is the javascript object that we have seen in react element
* Just `console.log(the component)` -> it will print the javascript object
```console
      0                 filter            0
0  0  0  0  0  0  0      =>            0  0  0
(old vdom)                             (new vdom)
```
* When we click on the button
* It will look into the old virtual DOM = 7 nodes
* And the new virtual DOM = 3 nodes
* It will calculate the difference (which is deletion of 4 nodes)
* The `Diffing` algorithm finds the difference between two virtual DOMs
* Then it will update the actual DOM
* This reconciliation is introduced in react 16
* When there's a change in the state variable, it will compare the virtual doms and update the actual dom
* It's called render cycle.
* Virtual DOM concept existed before, but react used it and made it popular

## 5. Why react is fast?
React fibre, it updates only the portion where it has changes.
* Open the elements panel to observe the DOM
* When we click the filter button, it will quickly update only the portion where it's required
* It doesn't re render everything.