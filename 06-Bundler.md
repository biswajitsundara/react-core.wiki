React is a library, which means that building a production-ready application solely with React is not feasible.
* To make a production ready app we need a `bundler`

## 1. What is bundler?
* A bundler is a tool or software that is used to combine and package various JavaScript files 
* and other assets (such as CSS, images, and fonts) into a single, optimized file or set of files for deployment.
* This process is known as bundling, and it helps improve the performance and efficiency of web applications
* by reducing the number of requests made to the server and minimizing the size of transferred data.
* Some popular bundlers are - webpack, parcel, vite, rollup

## 2. Webpack
* One of the most popular bundler is `webpack`
* Webpack allows developers to define how their application's assets should be processed, loaded, and bundled together.
* It can handle complex dependencies, transpile modern JavaScript code into older versions for broader browser compatibility, 
* and optimize assets for production use.
* The `create-react-app` uses `webpack` bundler with babel

## 3. Install the bundler
* We need a bundler to bundle (optimize the code & package) our react application.
* Install the package `npm i -D parcel`
* Here the flag `-D` installs the package as dev dependency.
* We install it as dev dependency because we don't need parcel in production

## 4. Install React
* install react `npm i react`
* install react dom `npm i react-dom`
* We install it as dependency because we would need react in production.

## 5. Igniting our App
* start the server `npx parcel index.html`
* npx means execute the package
