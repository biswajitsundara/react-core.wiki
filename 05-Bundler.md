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

## 3. Node Project
* Create an empty project `react-core`
* Initialize the folder to be a node project `npm init`
* This will create a `package.json` file
* package.json is the configuration file for npm
* It is used to manage dependencies
* npm actually doesn't have a name, but by the work it does, it's `node package manager`

## 4. Install the bundler
* We need a bundler to bundle (optimize the code & package) our react application.
* Install the package `npm i -D parcel`
* Here the flag `-D` installs the package as dev dependency.

## 5. Difference between Dev dependency & normal dependency?
`devDependencies` are used for development, testing, and building the project. `dependencies` are used for the production runtime of the application.

### DevDependencies
* `DevDependencies` are packages that are required during the development and testing phases of a project 
* but are not needed when the application is running in production.
* Typical examples of devDependencies include testing frameworks (e.g., Jest, Mocha), 
* build tools (e.g., Webpack, Babel, Parcel), code linters, development server tools, 
* and other utilities used for development, debugging, and building the project.
* Usually installed by command `npm install --save-dev` or `npm i -D`

### Dependencies
* dependencies are packages that application depends on to work properly in a production environment 
* These packages are used by the application when it's deployed and running in a production server.
* Dependencies typically include libraries and modules that provide core functionality to the application, 
* Such as web frameworks `Express`, database connectors `mongoose`, and other runtime dependencies.
* Installed using the `npm install` command, and they are listed in the `dependencies` section of the package.json file.