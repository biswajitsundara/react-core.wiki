## 1. Making API calls
We can make API calls in the `componentDidMount` life cycle method.
* We can make componentDidMount, componentDidUpdate etc life cycle methods as `async`
* If we recall, we can't make the useEffect as async in functional components.
* There's another life cycle method `componentDidUpdate` it's called after the component is updated.
* So here how it executes

```console
  ---- MOUNTING ----
  Constructor is called (sets the dummay data)
  Render is called (with dummy data)
       - HTML is loaded on screen with dummy data
  Component Didmount is called
       - the API call is made
       - this.setState sets the state with actual data

 ---- UPDATE ------
   When the state changes, update cycle is invoked
   Render method is called again (but with actual data)
        - HTML is loaded with actual data
   component did update is called.
```

```js
import React from "react";

class Profile extends React.Component {
  constructor() {
    super();
    this.state = {
      userInfo: {
        name: "dummy name",
        location: "default"
      },
    };
  }

  async componentDidMount() {
    const data = await fetch("https://api.github.com/users/biswajitsundara");
    const info = await data.json();

    this.setState({
      userInfo: info,
    });
  }

  componentDidUpdate(){
    console.log('Component did update is called.')
  }

  render() {
    debugger
    const { name, location, avatar_url} = this.state.userInfo;
    return (
      <>
        <img src={avatar_url} alt="profile_photo" />
        <h2>{name}</h2>
        <p>{location}</p>
      </>
    );
  }
}

export default Profile;
```

## 2. Lifecycle Methods vs useEffect
* Never compare class component life cycle methods to `useEffect` hook
* But we can compare and see how both the things work differently.
* The useEffect hook is called after the first render, and when the dependency array changes. However componentDidMount is called only once after the first render, subsequent renders the componentDidUpdate & componentWillUnmount methods are called.
```js
//useEffect with state variable count
//When the count changes, the useEffect is called.
useEffect(()=>{
},[count])

//Similar implementation in Class Component
componentDidUpdate(prevProps, prevState){
  if(this.state.count !=== prevState.count){
     //do something
  }
}
```
```js
//Lets say we have two state variables count1, count2 
useEffect(()=>{
},[count1, count2])

//class component
componentDidUpdate(prevProps, prevState){
  if(this.state.count1 !=== prevState.count1 || this.state.count2 !=== prevState.count2 ){
   }
}
```

```js
//Lets say we have two separate useEffect hook for two different purposes
useEffect(()=>{
},[count1])

useEffect(()=>{
},[count1])

//class component
componentDidUpdate(prevProps, prevState){
  if(this.state.count1 !=== prevState.count1 ){
   }

  if(this.state.count2 !=== prevState.count2 ){
  }
}
```

## 3. ComponentwillUnmount
* The `componentWillUnmount` lifecycle method is part of the React class component API
* It is called just before a component is removed from the DOM (unmounted). 
* When we move from one component to another (using react router) then it will unload the component
* That time componentwillunmount will be called.
* This method is often used to perform cleanup tasks such as canceling network requests, clearing timers, or unsubscribing from event listeners 
* to prevent memory leaks and ensure that the component doesn't continue to operate after it has been removed from the UI.
* When we are moving from home to about us page, contact us page we are not actually navigating pages
* Here pages are not loading only components are loading. 
* So we will have to cleanup resources when the component goes out

#### The Problem
* If we go to the Aboutus page for the first time, it will start the timer and print contact us page every second
* Now if we move to Home Page from About us page, still it will continue printing the statement.
* That's not correct behavior, we have moved away however it's still doing something that's part of About us page.
* The situation worsens if we visit About us page again, it will start one more timer.
* Eventually this will blow up our application after a certain time.
```js
class Aboutus extends React.Component{
  async componentDidMount() {    
    setInterval(()=>{
        console.log('Contact us page');
    },1000)
  }
}
```
#### The Solution
```js
async componentDidMount() {
    this.timer = setInterval(() => {
      console.log("Contact us page");
    }, 1000);
  }

componentWillUnmount() {
   clearInterval(this.timer);
}
```
```js
// The same problem will occur in useEffect also
// So we need to cleanup in the return function.
useEffect(()=>{
    const timer = setInterval(() => {
        console.log("Contact us page");
      }, 1000);

    return () =>{
       clearInterval(timer);
    }
  }[]);
```

## Why we can't add async to useEffect but we can add async componentDidupdate etc?
We cannot directly use `async` with the `useEffect` hook for a couple of reasons
#### Effect Cleanup
* `async` functions return a `Promise`, and useEffect expects its cleanup function (if provided) to return either `nothing` or a `function`. 
* When we return a Promise from an effect function, React doesn't know how to handle it as a cleanup action.
#### Order of Operations 
* useEffect is designed to handle side effects, but it needs to be synchronous for scheduling and execution purposes. 
* If you make it async, it can potentially lead to unpredictable behavior, especially when dealing with updates and unmounting.
#### Using async code
* We can still use async inside useEffect with different structure
* We can have async code within useEffect without directly marking useEffect itself as async.
```js
useEffect(() => {
  const fetchData = async () => {
    try {
      const response = await fetch('https://api.example.com/data');
      const data = await response.json();
      // Do something with the data
    } catch (error) {
      // Handle errors
    }
  };

  fetchData();
}, []);
``` 
* `componentDidUpdate` is a class component lifecycle method, and we can make it async because class components have a different execution model than functional components with hooks.