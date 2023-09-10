Let's look into the different use cases how can we build elements using React.createElement.

## 1. Nested Elements
```html
<div id="parent">
   <div id="child">
      <h1>Hello World</h1>
   </div>
</div>
```
```js
const parentDiv = React.createElement(
  "div",
  { id: "parent" },
  React.createElement(
    "div",
    { id: "child" },
    React.createElement("h1", {}, "Hello World")
  )
);
```

## 2. Nested & siblings
Use arrays [] and keep the siblings separated by comma.
```html
<div id="parent">
   <div id="child">
      <h1>Hello World</h1>
      <h2>Hello Bharat</h2>
   </div>
</div>
```

```js
const parentDiv = React.createElement(
  "div",
  { id: "parent" },
  React.createElement(
    "div",
    { id: "child" },
    [React.createElement("h1", {}, "Hello World"),
    React.createElement("h2", {}, "Hello Bharat")]
  )
);
```

## 3. Nested siblings
```html
<div id="parent">
   <div id="child1">
      <h1>Hello World</h1>
      <h2>Hello Bharat</h2>
   </div>
   <div id="child2">
      <h1>Hello World</h1>
      <h2>Hello Bharat</h2>
   </div>
</div>
```

```js
const parentDiv = React.createElement(
  "div",
  { id: "parent" },
  [ React.createElement(
    "div",
    { id: "child1" },
    [React.createElement("h1", {}, "Hello World"),
    React.createElement("h2", {}, "Hello Bharat")]
  ),
  React.createElement(
    "div",
    { id: "child2" },
    [React.createElement("h1", {}, "Hello World"),
    React.createElement("h2", {}, "Hello Bharat")]
  )]
);
```