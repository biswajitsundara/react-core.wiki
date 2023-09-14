## 1. Adding Scripts
* Go to package.json and add the scripts
* under scripts add "start": "parcel index.html"
* under scripts add "build": "parcel build index.html"
* So we can now `run npm run` start to start the development server
* We can use `npm run build` to build the project for production.
* npm run start or npm start - anything is fine
* However npm run build - we will have to mention run


## 2. React Element
* React Element is not a HTML element, it's a javascript object
* When we render the object, it becomes HTL element
* `React Element ====> Object =====> HTML DOM Element (render)`
* `React.createElement('h1',{},'Hello');` returns an object not html
* when we render the object in DOM, it becomes html element
* It will replace anything that's inside `<div id="root">`
* So some people write it this way
```html
<body>
    <div id="root">
      <h1> Not Rendered </h1>
    </div>
    <script type="module" src="./index.js"></script>
  </body>
```
* So if you see not rendered on screen that means there's a problem in the render

## 3. JSX
* It becomes really clumsy with React.createElement, not developer friendly
* So we can use JSX
* JSX is not related to React, it can work without React also
* JSX is not HTML in javascript, JSX is like HTML in JS
* This is JSX

```js
const heading = <h1 id="heading">Hello</h1>
```

## 4. How JSX works
* Javascript is what JS Engine understands and JSX is not understood by JS Engine
* So JSX is not pure javascript
* JSX is transpiled to Javascript -> before it reaches to the browser
* Parcel does this for us (the babel is transpiling the code)
* Babel converts from JSX to JS
* `JSX ===> converts to React.createElement ===> Converts to Object --> Renders`
* Go to Babel website and put JSX, we will see React.createElement
* Babel converts from JSX to React.createElement
* In JSX, instead of class, we need to use className
* all attributes should be in camel case. tabIndex etc.
* if it's in multiple lines, use round brackets `( )`


## Reference
* Explore Babel