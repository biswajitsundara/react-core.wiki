Event listeners work similarly in React to how they work in regular JavaScript
* React provides a synthetic event system that normalizes events across different browsers
* making it easier to work with events consistently.

## 1. Event Handling:
* We typically add event handlers as attributes to JSX elements.
* Event handlers are functions that will be called when a specific event occurs on the DOM element
```js
const EventDemo = () => {

  const handleClick = () => {
    console.log("Button clicked");
  };

  return <button onClick={handleClick}>Click me</button>;
};

export default EventDemo;
```
## 2. Event Object
React provides a synthetic event object that wraps the native browser event object.
* This synthetic event object ensures consistent behavior across different browsers.
* We can access the event object as the first argument in your event handler function.
```js
 const handleClick = (event) => {
    console.log("Button clicked");
    console.log(event);
  };
  
 return <button onClick={handleClick}>Click me</button>;
};
```

## 3. State Management
* We can use state to manage data that changes in response to events.
* When an event occurs and we want to update the component's state, use the `setState` method to trigger a re-render.
```js
import { useState } from "react";

const EventDemo = () => {
  const [count, setCount] = useState(0);
  const handleClick = () => {
    setCount(count + 1);
  };
  return (
    <>
      <p>{count}</p>
      <button onClick={handleClick}>Counter</button>
    </>
  );
};

export default EventDemo;
```

## 4. Inline EventHandlers
* We can observe while calling the click handler we used the function name without the round brackets `()`
* We use `onClick={handleClick}` instead of `onClick={handleClick()}`
* If we want to write an inline function we can use this way 
```js
onClick={()=>handleClick()}
onClick={(e)=>handleClick(e)}
onClick={()=>console.log('Hello')}
```


## 5. Event Propagation:
* React handles event propagation for you. 
* We need not to worry about event bubbling or capturing in most cases because React's synthetic events normalize these behaviors.


