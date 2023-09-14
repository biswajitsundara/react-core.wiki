## 1. Adding Scripts
* Go to package.json and add the scripts
* under scripts add "start": "parcel index.html"
* under scripts add "build": "parcel build index.html"
* So we can now `run npm run` start to start the development server
* We can use `npm run build` to build the project for production.
* npm run start or npm start - anything is fine
* However npm run build - we will have to mention run


## 2. React Element
* A React Element is not an HTML element. it's a JavaScript object.
* When we render this object, it becomes an HTML element.
* The process can be summarized as follows: `React Element ===> JavaScript Object ===> HTML DOM Element (after rendering)`.
* For example, `React.createElement('h1', {}, 'Hello');` returns a JavaScript object, not an HTML element.
* When we render this object in the DOM, it becomes an HTML element.
* React elements are used to replace content inside a specified DOM element, typically within a `<div id="root">`
* As a result, if you don't see your content rendered on the screen, there may be an issue with the rendering process.

## 3. JSX
* It becomes really clumsy with React.createElement, not developer friendly
* So we can use JSX
* JSX is not related to React, it can work without React also
* JSX is not HTML in javascript, JSX is like HTML in JS
* This is JSX

```js
const heading = <h1 id="heading">Hello</h1>
```


