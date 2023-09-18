Exporting is the mechanisms for exporting values, functions, or objects from a module so that they can be imported and used in other modules.
* Please note this is Javascript feature and not React

## 1. Default Export
* A module can have one default export.
* The default export is the primary export from the module and doesn't require curly braces {} when importing.
* Typically used for exporting a single value, function, or class from a module.
```js
const DefaultChild = () => {
  return <h1>Child</h1>;
};

export default DefaultChild;
```
```js
import DefaultChild from "./DefaultChild";

const Parent = () => {
  return <DefaultChild />;
};

export default Parent;
```
* We can give the default export any name you like during import.
* Here the component name is `DefaultChild` however during import we have used `Child`
```js
import Child from "./DefaultChild";

const Parent = () => {
  return <Child />;
};

export default Parent;
```

## 2. Named Export
* A module can have multiple named exports.
* Named exports are enclosed in curly braces {} during import, and we must use the exact name of the exported entity.
* Used for exporting multiple values, functions, or classes from a module.
```js
export const Header = () => <h1>Header</h1>;
export const Body = () => <h1>Body</h1>;
```
```js
import { Header, Body } from "./NamedChild";

const Parent = () => {
  return (
    <>
      <Header />
      <Body />
    </>
  );
};

export default Parent;
```
* We can rename the name while importing this way `import {Header as header1} from '../'`

## 3. Mixing both
We can have named & default export both in a file.
```js
export const Banner = () => <h2>Banner</h2>

const Dashboard = () => {
    return ( <h1>Dashboard</h1> );
}
 
export default Dashboard;
```
```js
import Dashboard, { Banner } from "./MixDefault";

const Parent = () => {
  return (
    <>
      <Banner />
      <Dashboard />
    </>
  );
};

export default Parent;
```