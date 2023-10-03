Prop drilling refers to the process of passing data (props) from a parent component to a deeply nested child component through intermediary components that don't actually use the data themselves. 
* This can result in code that is harder to maintain and understand 
* It requires you to pass props through multiple levels of components, 
* even if some of those components don't need the props for their own functionality.

## Scenario 1
Suppose we have a React application with a component hierarchy like this
* If we want to pass some data from the `App` component to the `GrandchildComponent`
* but the `ParentComponent` and `ChildComponent` don't need that data
* we might end up passing the data through all the intermediate components
```console
- App
  - ParentComponent
    - ChildComponent
      - GrandchildComponent
```

## Scenario 2
* In react data always flows from parent -> child and so on
* But we can't skip any intermediate nodes
* If our application has the below hierarchy
```console
Restaurant Menu
   Restaurant Category
          Item List
```
* Then we can't pass data from the `restaurant menu` to `Item List` directly
* We will have to pass data to the intermediate parents i.e Restaurant Category in this case
* Which means we are passing data to a component who doesn't need it.
* The situation becomes worse when we have so many intermediate nodes
```js
//App
import RestaurantMenu from "./RestaurantMenu";

const RestApp = () => {
  return <RestaurantMenu restaurantName={"Meghna Foods"} />;
};

export default RestApp;
```
```js
import RestaurantCategory from "./RestaurantCategory";

const RestaurantMenu = (props) => {
  return (
    <div>
      <h1>{"Restaurant Menu"}</h1>
      <RestaurantCategory restaurantName={props.restaurantName} />
    </div>
  );
};

export default RestaurantMenu;
```
```js
import ItemList from "./ItemList";

const RestaurantCategory = (props) => {
  return (
    <div>
      <h2>{"Veg & Nonveg Foods"}</h2>
      <ItemList restaurantName={props.restaurantName} />
    </div>
  );
};

export default RestaurantCategory;
```
```js
const ItemList = (props) => {
  return (
    <div>
      <h3>{props.restaurantName}</h3>
      <p>{"Biryani"}</p>
    </div>
  );
};

export default ItemList;
```
## Summary
* Here we are passing data from apps -> Restaurant Menu -> Restaurant Category -> Item List
* This is called prop drilling
* 1 level of nesting is okay like parent to child, 
* However if we have 10 levels of nesting that's really bad
* So we will have to move data to a central place and from where components can access.
* This is where context api comes into picture.