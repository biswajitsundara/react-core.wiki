In React, there are several ways to add styles to a component.

## 1. Inline Style (separate object)
We can use inline styles by passing a JavaScript object with style properties as a prop to the component. 
* Inline styles are defined directly within the component's JSX.
* It's useful for dynamic styling based on component state or props.
```js
const Styledemo = () => {
  const styleCard = {
    color: "red",
    backgroundColor: "skyblue",
    width: "250px",
    height: "200px"

  };
  return (
    <div style={styleCard}>
      <h1>Hello World</h1>
    </div>
  );
};

export default Styledemo;
```
## 2. Inline Style (directly in JSX)
We can write styles directly in the JSX
* Remember we need to style as object
* So the syntax is `style= {style object}`
* The style object is nothing but css properties wrapped in `{ }`
```js
<p  style={{color: 'red'}}>This is demo text</p>
```
* If we have multiple properties, we can put a comma and add the next property
```js
<p  style={{color: 'red', fontSize: '20px'}}>This is demo text</p>
```

## 3. External styles
* We can create separate CSS files and import them into our React components. 
* This approach is known as CSS Modules or using traditional CSS files.
* Here, MyComponent.css would contain the styles for the component.
```css
//MyComponent.css
.my-component {
  background-color: crimson;
  height: 200px;
  width: 200px;
  padding: 5px;
}
```
```js
import "./MyComponent.css";

const MyComponent = () => {
  return (
    <div className="my-component">
      <h1 style={{ color: "white", fontSize: "20px" }}>Hello World</h1>
      <p>This is demo text</p>
    </div>
  );
};

export default MyComponent;
```