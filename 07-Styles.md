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

## 3. Inline CSS with Template Literals
* We can also use template literals to create inline styles within your JSX. 
* This is similar to inline styles but allows for more dynamic control.
```js
const Styledemo = () => {
  const textColor = 'blue';

  return (
      <h1 style={ {color: `${textColor}`} }>Hello World</h1>
  );
};

export default Styledemo;
```

## 4. External styles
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
## 5. CSS -JS Libraries (Styled Components)
We can use css in JS Libraries (e.g styled components)
* These libraries allows us to write component-scoped styles directly in your component files.
* install styled component before using the belo code.
* CSS-in-JS libraries often provide advanced features like theming and prop-based styling.
```js
import styled from 'styled-components';

const StyledDiv = styled.div`
  color: blue;
  background-color: lightgray;
`;

const MyComponent = () => {
  return <StyledDiv>Hello, World!</StyledDiv>;
};
```

## 6. CSS Preprocessors
* We can use CSS preprocessors like SASS or LESS to write more maintainable and organized styles 
* and then import the precompiled CSS into your React components.