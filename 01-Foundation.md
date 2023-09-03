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