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

## 3. ComponentwillUnmount
* The `componentWillUnmount` lifecycle method is part of the React class component API
* It is called just before a component is removed from the DOM (unmounted). 
* When we move from one component to another (using react router) then it will unload the component
* That time componentwillunmount will be called.
* This method is often used to perform cleanup tasks such as canceling network requests, clearing timers, or unsubscribing from event listeners 
* to prevent memory leaks and ensure that the component doesn't continue to operate after it has been removed from the UI.

