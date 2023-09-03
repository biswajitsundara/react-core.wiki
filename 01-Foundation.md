Let's say we have a simple heading `Hello World` on a page.

## 1. Using Only JavaScript
* The document, innerText, getElementById are working as those are recognized by the browser.
* The browser has a javascript engine and the above functions, variables are understood to the javascript compiler
* Just go to browser console and type `document` or `document.createElement`

```html
<html>
  <head>
    <title>Simulating React</title>
  </head>
  <body>
    <div id="root"></div>
    <script>
      const heading = document.createElement("h1");
      heading.innerText = "Hello World";

      const root = document.getElementById("root");
      root.appendChild(heading);
    </script>
  </body>
</html>
```

## 2. Let's bring React
The easiest way to bring react to our html is using the CDN links
* Just by adding the two cdn links `react` & `react-dom` to our body
* We can go to console and type `React` it will give us the output.
```js
<body>
    <div id="root"></div>
    <script
      crossorigin
      src="https://unpkg.com/react@18/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"
    ></script>
  </body>
```

## 3. What is React?
* React is a `Javascript` library for building user interfaces.
* The difference between a framework & library is
* A framework dictates the overall structure (directory, files, configuration) and provides a set of rules to follow.
* Where as a library is collection of functions, classes, and utilities that we can import & use it as per our need.
* Like how we have functions written in the above react CDN links, we can just import the functions and use them.
* We can import React to any other frameworks and use it, we can have it in only header, sidebar or footer also
* However in frameworks we can't really do that.


## 4. React & React DOM
We will observe that we are importing two libraries `react` & `react-dom`
* The `react` library is the core file for react.
* It provides functionality for defining react components, JSX, state management, life cycle methods, hooks
* Simply go to browser console and type `React` to see what all it offers.
* The `react-dom` library is used to manipulate the dom.
* It includes `ReactDOM.render()` to render the component, `ReactDOM.hydrate()` for server side rendering (SSR)
* We need this library when we render the react component on the browser, it handles the interaction between `react` & `DOM`
* Why there are two files and not combined in one file? The reason is react is also used in react native.

## 5. First Script
* Here the createElement is creating the h1 element with text
* Then we are creating the root element and then rendering the element on the root.
```js
 <script>
   <div id="root"></div>
   const heading = React.createElement('h1', {}, 'Hello React');
   const root = ReactDOM.createRoot(document.getElementById('root'));
   root.render(heading);
  </script>
```