There are two parts, first react will `create the root` & then `render` the app component.

### Philosophy
React's philosophy is to update the DOM using javascript
* React element is nothing but a javascript object
* props = children + attributes

## 1. ReactDOM.createRoot
* It's a function provided by the React library (react-dom library)
* It allows us to create a new `root` for our React application.
* This function is typically used in React Concurrent Mode, which is a set of new features and improvements in React 
* that make it more responsive and better at handling asynchronous updates.
* In `React Concurrent Mode`, we can have multiple roots in your application, each representing a separate part of the UI. 
* This allows you to prioritize and schedule updates independently for different parts of your application, 
* which can improve the overall user experience.

```js
import React from 'react';
import ReactDOM from 'react-dom';

const root = ReactDOM.createRoot(document.getElementById('root'));

// Use the root to render your React component
root.render(<App />);
```
* In the code above, ReactDOM.createRoot is used to create a new root for rendering a React component (<App />) 
* into an HTML element with the id of 'root'

```js
//React-dom library
export function createRoot(container: Element | DocumentFragment, options?: RootOptions): Root;
```

## 2. Create Root (Deep dive)
```js
function createRoot(container, options) {
  if (!isValidContainer(container)) {
    throw new Error("createRoot(...): Target container is not a DOM element.");
  }

  warnIfReactDOMContainerInDEV(container);
  var isStrictMode = false;
  var concurrentUpdatesByDefaultOverride = false;
  var identifierPrefix = "";
  var onRecoverableError = defaultOnRecoverableError;
  var transitionCallbacks = null;

  if (options !== null && options !== undefined) {
    {
      if (options.hydrate) {
        warn(
          "hydrate through createRoot is deprecated. Use ReactDOMClient.hydrateRoot(container, <App />) instead."
        );
      } else {
        if (
          typeof options === "object" &&
          options !== null &&
          options.$$typeof === REACT_ELEMENT_TYPE
        ) {
          error(
            "You passed a JSX element to createRoot. You probably meant to " +
              "call root.render instead. " +
              "Example usage:\n\n" +
              "  let root = createRoot(domContainer);\n" +
              "  root.render(<App />);"
          );
        }
      }
    }

    if (options.unstable_strictMode === true) {
      isStrictMode = true;
    }

    if (options.identifierPrefix !== undefined) {
      identifierPrefix = options.identifierPrefix;
    }

    if (options.onRecoverableError !== undefined) {
      onRecoverableError = options.onRecoverableError;
    }

    if (options.transitionCallbacks !== undefined) {
      transitionCallbacks = options.transitionCallbacks;
    }
  }

  var root = createContainer(
    container,
    ConcurrentRoot,
    null,
    isStrictMode,
    concurrentUpdatesByDefaultOverride,
    identifierPrefix,
    onRecoverableError
  );
  markContainerAsRoot(root.current, container);
  var rootContainerElement =
    container.nodeType === COMMENT_NODE ? container.parentNode : container;
  listenToAllSupportedEvents(rootContainerElement);
  return new ReactDOMRoot(root);
}
```

## 3. Render
The render method is responsible for rendering the component on the UI.
* The Root interface has two methods `render` & `unmount`
* This `render` method takes one argument, `children` which is of type `React.ReactNode`
* This method is used for rendering content into a root element. 
* The React.ReactNode type is a common type in React that can represent various types of content that can be rendered
* such as components, JSX elements, strings, etc.
* The `unmount` method doesn't take any argument.
* It is used to unmount (remove) the rendered content from the root element, 
* effectively cleaning up any resources associated with it.
* This is important for memory management and resource cleanup in React-like libraries.
```js
export interface Root {
    render(children: React.ReactNode): void;
    unmount(): void;
}
```
```js
const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<HeadingComponent3 />);

or
parentDiv = React.createElement(...)
ReactDOM.render(parentDiv, document.getElementById("root"));
```

## 4. Summary
* The old approach - Earlier we were doing `ReactDOM.render(<App />)`
* The `render` method takes the javascript object (React Element)  & convert it to html tags and put it in DOM
* Never think React.createElement creates HTML , NO it doesn't
* It creates javascript object, while rendering it converts to HTML