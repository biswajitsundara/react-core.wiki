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
## 3. Context Scope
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

## 4. Nested Context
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

## 5. Live Update
Let's say we have an input box to change the username
* And we want to display the username in all the components.
* So we will have to pass the `setUserName` function in the context to other components.

```js
import { useContext } from "react";
import UserContext from "./UserContext";
import "./Style.css";

const Body = () => {

  const {setUserName, loggedInUser} = useContext(UserContext);
  return (
    <div className="Body">
      <p>{`These are the action items for you ${loggedInUser}`}</p>
      <label htmlFor="">{"Username"}</label>
      <input type="text" value={loggedInUser} onChange={(e)=> setUserName(e.target.value)}/>
    </div>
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
import SideBar from "./SideBar";

const AppUpdate = () => {
  const [userName, setUserName] = useState();

  //Authentication
  useEffect(() => {
    const data = {
      name: "Biswajit Sundara",
    };
    setUserName(data.name);
  }, []);

  return (
    <UserContext.Provider value={{ loggedInUser: userName, setUserName }}>
      <div className="App">
        <Header />
        <SideBar />
        <Body />
      </div>
    </UserContext.Provider>
  );
};

export default AppUpdate;
```


```js
import { useContext } from "react";
import UserContext from "./UserContext";
import './Style.css'

const Header = () => {
  const data = useContext(UserContext);

  return (
    <div className="header">
      <h1>{`Hello ${data.loggedInUser}`}</h1>
    </div>
  );
};

export default Header;
```
```js
import "./Style.css";
import { useContext } from "react";
import UserContext from "./UserContext";

const SideBar = () => {
    const data = useContext(UserContext);

  return (
    <div className="sidebar">
      <h4>{`Profile`}</h4>
      <p>{data.loggedInUser}</p>
    </div>
  );
};

export default SideBar;
```
## 6. Classbased
* We can use context API in class components also
* We will have to use the consumer `UserContext.Consumer`
```js
import React, { Component } from "react";
import UserContext from "../Basics/UserContext";

class Contactus extends React.Component {
  render() {
    return (
      <div>
        <h1>{"About us"}</h1>
        <UserContext.Consumer>
            {/* {(data)=> console.log(data)} */}
            {({loggedInUser})=> <h1>{loggedInUser}</h1>}
        </UserContext.Consumer>
      </div>
    );
  }
}

export default Contactus;
```
