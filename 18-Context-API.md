The Context API helps in sharing state and props across components in a React application without using props drilling

## 1. Basic Example
Let's say we have to display the user name in both header & body component
```js
//Create the context
import { createContext } from "react";

const UserContext = createContext({
    loggedInUser: "Default User"
})

export default UserContext;
```
```js
// Use Header component
import { useContext } from "react";
import UserContext from "./UserContext";

const Header = () => {
  const data = useContext(UserContext);

  return (
    <div>
      <h1>{`Hello ${data.loggedInUser}`}</h1>
    </div>
  );
};

export default Header;
```
```js
//Body Component
import { useContext } from "react";
import UserContext from "./UserContext";

const Body = () => {
  const data = useContext(UserContext);
  return (
    <p>{`These are the action items for you user ${data.loggedInUser}`}</p>
  );
};

export default Body;
```
```js
//App
import Header from "./Basics/Header";
import Body from "./Basics/Body";
const ContextApp = () => {
  return (
    <>
      <Header />
      <Body />
    </>
  );
};

export default ContextApp;
```

## 2. Update Context
* Let's say we have `loggedInUser` default value as `default user` in the user context
* If we want to update the context value and provide it to other components
* Then we will have to use context provider and wrap at the top level.
* If we want the context value to be applied whole app, then we need to wrap the app component.
```js
//User context
import { createContext } from "react";

const UserContext = createContext({
    loggedInUser: "Default User"
})

export default UserContext;
```
```js
import { useContext } from "react";
import UserContext from "./UserContext";

const Header = () => {
  const data = useContext(UserContext);

  return (
    <div>
      <h1>{`Hello ${data.loggedInUser}`}</h1>
    </div>
  );
};

export default Header;
```
```js
import { useContext } from "react";
import UserContext from "./UserContext";

const Body = () => {
  const data = useContext(UserContext);
  return (
    <p>{`These are the action items for you user ${data.loggedInUser}`}</p>
  );
};

export default Body;
```
```js
import { useEffect } from "react";
import UserContext from "./UserContext";
import { useState } from "react";
import Header from "./Header";
import Body from "./Body";

const AppUpdate = () => {
  const [userName, setUserName] = useState();

  //Authentication
  useEffect(() => {
    const data = {
      name: "Biswajit",
    };
    setUserName(data.name);
  }, []);

  return (
    <UserContext.Provider value={{ loggedInUser: userName }}>
      <div className="App">
        <h1>{"Hello"}</h1>
        <Header />
        <Body />
      </div>
    </UserContext.Provider>
  );
};

export default AppUpdate;
```
## Context Scope
The context scope depends on what are the components we are wrapping with the provider
* This will apply the context value only to the header component
* All other places the value will be default user.
```js
<div className="App">
     <UserContext.Provider value={{ loggedInUser: userName }}>
        <Header />
     </UserContext.Provider>
        <Body />
</div>
```
* So we can apply the context to the whole app or a small portion of the app.

## Nested Context
* Can we have multiple contexts, nested contexts, the answer is yes.
* Here the value applied to Header will be 'Priyanka'
* And the value applied to all other places will be 'Biswajit'
```js
  //any component here will have default value
 <UserContext.Provider value={{ loggedInUser: userName }}>
      <div className="App">
        <h1>{"Hello"}</h1>
        <UserContext.Provider value={{ loggedInUser: "Priyanka" }}>
          <Header />
        </UserContext.Provider>
        <Body />
      </div>
 </UserContext.Provider>
```
