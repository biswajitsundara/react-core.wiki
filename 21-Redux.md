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

## 4. Redux DevTools
* Install this chrome extension to view the redux details
* We can see how the state changes, action, difference
* Shows log of everything that happens to the store/slice
* Gives trace - where exactly its called in the code
* We can get the testcase also
* Look at the bottom, we can find Log Monitor, Chart, RTK query, we can replay also
* We can replay live, 1x, 2x also

## 5. RTK Query
* In the vanilla Redux the `Redux Thung` was used
* `RTK query` is the new feature added to the Redux Toolkit
* Explore - https://redux-toolkit.js.org/rtk-query/overview

## 6. Best Practices
While subscribing to the store, don't subscribe to the entire store
* Though both methods achieve same result, the first approach is more efficient
```js
const cartItems = useSelector((store) => store.cart.items);
```
* The second approach subscribes to the entire store
```js
const store = useSelector((store) => store);
const cartItems = store.cart.items;
```
* In a store there could be other states like authentication which is not related to cart.
* However if we subscribe to the entire store, for authentication change also it will refresh the cart state and vice versa
* Subscribing to the entire store can trigger re-renders for all parts of the store, including unrelated states like authentication.
* To optimize performance, it's recommended to subscribe only to the specific part of the store that you need.




## Reference
https://redux-toolkit.js.org/
