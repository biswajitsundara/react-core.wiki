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