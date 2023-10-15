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

## 7. Recucers & Reducer
* In Redux slice often we create smaller reducer functions correspond to different parts of our state or handle specific actions related to that slice. 
* For example, in a `cartSlice`, we might have separate reducer functions for adding items to the cart, removing items, updating quantities, and more. 
* Each of these functions handles a specific piece of the cart state.
* So in the cartslice we have the key `reducers`
* While exporting we export as reducer e.g `cartSlice.reducer`
* `createSlice` generates an object with a reducer property that holds the combined reducer function for all the smaller reducer functions defined in your slice.
```console
//This will print an object where reducer is a key
console.log(cartSlice)

//This will print a function
console.log(cartSlice.reducer)
ƒ (state, action) {
      if (!_reducer) _reducer = buildReducer();
         return _reducer(state, action);
}
```
* In Redux store configuration, we typically use the reducer key to specify the root reducer for your application. 
* The reducer should be the combined reducer that includes all the reducer functions from various slices in your application.
```js
const store = configureStore({
  reducer: {
    cart: cartReducer, // Add the cart reducer to the store
    // Other reducers...
  },
});
```
* Here `cartReducer` from cartSlice is used as one of the reducers in the Redux store. 
* This setup allows the store to handle actions related to the cart state using the cartReducer.

## 8. Mutating the States

#### Vanilla Redux
* It's generally recommended not to directly mutate the existing state. 
* In vanilla Redux, we should create a new copy of the state when making updates.
* For example, when adding an item to an array, we would create a new array with the changes
```js
const newState = [...state]; // Create a shallow copy of the state
newState.items.push(action.payload); // Modify the copied state
return newState; // Return the new state
```
* This approach ensures immutability because we are not modifying the original state directly.

#### Redux Toolkit
* In Redux toolkit, we will have to mutate the state
* When using Redux Toolkit, we can directly modify the state within the reducer, and Redux Toolkit will take care of creating a new state for us
```js
state.items.push(action.payload); // Modify the state directly
```
* Even though we are  modifying state directly, Redux Toolkit handles the immutability behind the scenes. 
* When we modify state like this, Redux Toolkit internally creates a new copy of the state, updates it, and returns it. 
* We can observe in vanilla redux we will have to return the state, In redux toolkit we don't need to return

## 9. Role of immer.js
* Immer.js plays a crucial role in Redux Toolkit, making it easier to work with immutable state updates in reducers.
* Redux toolkit uses `immer.js` to compare the previous state & the current state and gives the new state to use
* In reducer functions generated by createSlice, we have access to a special produce function provided by Immer. 
* We can use this function to create a draft of the state and make changes to it. 
* The produce function takes care of generating the new state based on your modifications.
```js
const todosSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      // With Immer, you can directly modify the draft state
      state.push(action.payload);
    },
    toggleTodo: (state, action) => {
      // You can also modify the draft state more complex updates
      const todo = state.find((item) => item.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;
      }
    },
  },
});
```

## 10. More on States
* Using `state = ["Biswajit"]` in a reducer function  will not update the cart because in this case, we are not mutating the state; instead, we are merely establishing a new reference.
* We will observe the state becomes empty however the UI won't reflect the changes because we are not mutating the state.
```js
clearCart: (state) => {
  state = []
  console.log(state)
},
```
* If we want to access current state of the redux, use the below.
```js
import { current } from "@reduxjs/toolkit";
clearCart: (state) => {  
  console.log(current(state));
},
```
* Another way of clearing the cart is
```js
clearCart: (state) => {
  return {items:[]} 
},
```
* Because the original state `{items: ['pizza]}`


## Reference
https://redux-toolkit.js.org/
