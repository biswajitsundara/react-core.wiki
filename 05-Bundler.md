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
* We install it as dev dependency because we don't need parcel in production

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

## 6. Difference between ^ and ~
The caret (^) and tilde (~) symbols are used to define version ranges for dependencies. 
* They provide a way to specify which versions of a package are acceptable for your project.
* We can also remove `^ or ~` and keep only 2.8.3, it will always be 2.8.3
* Generally `^` is recommended however ~ will be useful when we want to ensure compatibility for bug fixes etc.

### Caret (^)
  * The caret symbol (^) allows for flexible versioning of dependencies.
  * Accepts any version greater than or equal to the specified version but less than the next major version.
  * E.g if we specify `^2.0.0`, it means we are okay with versions 2.0.0 to 2.9.9 but not 3.0.0.
  * Basically it updates automatically to minor versions (e.g 2.8.3 --> to 2.8.4)
  * "^2.0.0" allows versions like 2.0.0, 2.1.0, 2.1.1, but not 3.0.0.

### Tilde (~):
* The tilde symbol (~) is used for more restrictive versioning.
* Accepts any version greater than or equal to the specified version but less than the next minor version (including patch releases).
* If we specify "~1.2.3", it means we are okay with versions starting from 1.2.3 up to, but not including, 1.3.0.
* "~1.2.3" allows versions like 1.2.3, 1.2.4, 1.2.5, but not 1.3.0.

## Package.lock.json
* The `package-lock.json` file is used to lock down the specific versions of dependencies that our project uses.
* It was introduced to address the problem of "dependency hell,"
* where different developers or environments could potentially install slightly different versions of your project's dependencies, leading to compatibility and stability issues.

### Dependency Locking: 
  * The package-lock.json file serves as a manifest that records the exact versions of every package and its sub-dependencies 
  * that were installed when we run `npm install` 
  * This ensures that all team members and environments install the same versions of dependencies.
  * If we use `npm ci` or `npm clean install` it will install from package.lock. json instead of npm cache.

### Version Resolution: 
* When we specify a dependency in `package.json` file without pinning it to a specific version (e.g., "express": "^4.17.1")
* npm will use the `package-lock.json` file to resolve and install a specific version of that dependency. 
* This prevents unexpected updates to dependencies that could break your application.

### Deterministic Builds: 
* The package-lock.json file contributes to `deterministic` builds, 
* which means that every time we install dependencies on a different machine or at a different time, 
* we will get the same set of dependency versions, ensuring consistency in your project.

### Security and Integrity: 
* The package-lock.json file also includes checksums and integrity hashes for each package, 
* providing a level of security by verifying that the package contents haven't been tampered with or corrupted.

### Automatic Updates: 
* When we modify our package.json to update a package's version range (e.g., "express": "^4.17.2"), 
* running npm install will automatically update the package-lock.json file to reflect the new version.

To summarize the package.lock.json will have exact versions for the dependencies and ensures the exact same version that we are using in our local is used in production when we deploy so there won't be any gap. It also downloads the other packages on which our main package is dependent. This is called transitive dependency. Everyone in the team needs to use the same version, so package.lock.json must be comitted to the git repo.

## Node_Modules
* We will notice all packages are installed under node_modules.
* Every package mantains it's own `package.json` file
* If we go to node_modules and check parcel, it will have it's own package.json file.
* we will see the dependency & dev dependency for the parcel package.
* Don't commit node_modules folder to git, as we can `regenerate` it from package.json
* Add this in the `.gitignore`