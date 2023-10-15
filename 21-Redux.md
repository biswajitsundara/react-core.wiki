Redux is an open-source JavaScript library commonly used for managing the state of a web application. 
* People often get confused that Redux is part of project (that's not true)
* Redux and React are separate projects, Redux is used for state management & React is for building user interfaces. 
* Basically react works in `UI layer` & redux works in the `data layer`
* Redux can be used together with React & other JavaScript frameworks also like Angular, Vue etc.
* Redux is not the only state management library, we have so many other libraries, `zustand` is one such popular library.

## 1. How to setup
Install below two libraries
* react-redux (npm i react-redux)
* redux-tool kit (npm i @reduxjs/toolkit)

## 2. Difference between Redux & Redux Tool Kit?
* Redux was more complicated than redux toolkit
* Redux used to need more packages
* Redux requires too much boiler plate code

## 3. How does it work?
#### Updating Data
* Clicking the "Add" button dispatches an action.
* This action calls a function (reducer function)
* The function updates the slice of the store (e.g cart slice)
#### Reading Data
* We can read the data from Redux Store (e.g cart slice) using `selector`
* Then the selector will update the React element like the cart.
* This selector will subscribe to the store
* So if the value in store changes, it will pick the changes and update the react elements.

![](https://github.com/biswajitsundara/react-core/blob/master/docs/redux-img.jpg)


## Reference
https://redux-toolkit.js.org/
