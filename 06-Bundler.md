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

## 6. Parcel
#### Development Server:
* Parcel builds our web application and provides a built-in development server 
* that allows us to view and interact with the application locally during the development process.

#### Auto Refresh:
* During development, when we change our code in the file & save, it reflects in the UI instantly.
* Parcel updates the application in the browser without needing a page refresh
* Parcel does it using HMR (Hot module replacement) in the development server
* There's a file watching algorithm (written in C++) used to track changes
* If there's a change, when we save, it builds again automatically and updates the UI
* This improves the developer experience.

#### Faster Builds
* When we trigger a parcel build, it creates `.parcel-cache` folder
* Parcel caches the binary files in this folder
* So the subsequent builds will be faster due to this cache.
* We can save files again and again and watch in the terminal the time it takes to build
* We can delete the `.parcel-cache` folder, it will regenerate again in the next build.

#### Image Optimization
* When we import images into your JavaScript or HTML files using import statements or src attributes, 
* Parcel automatically detects these images during the build process. 
* Then it optimize images to reduce their file sizes.
* Parcel uses image compression techniques to reduce the size of the images. 
* Lossy compression may reduce image quality slightly, but it tries to balance between image quality and file size reduction.
* After optimization, Parcel generates smaller, optimized image files. 
* These optimized images are used in our final bundled application

#### Minification
* Minification is the process of reducing the size of code files (usually JavaScript and CSS)
* Removes comments, whitespace, and unnecessary characters, as well as shortening variable and function names without changing the code's behavior.
* This results in a smaller JavaScript/CSS bundle that can be downloaded and parsed by browsers more quickly.
* The primary goal of minification is to reduce the file size of code to improve website performance by decreasing download times.
* Usually HTML files are not minified, we need additional plugin to do so.

#### Bundling
* Bundling refers to the process of taking various source files, such as JavaScript, CSS, HTML, and other assets, 
* and combining them into a smaller number of optimized files that are easier for web browsers to load and interpret. 
* `Entry points` - typically web apps have one more entry points, which are the main files that are loaded initially when a user visits your website. 
* Automatically scans these entry points and identifies `their dependencies`. Dependencies are files that are imported or referenced from the entry points. These can include other JavaScript modules, CSS files, images, fonts, and more.
* Parcel `bundles` all the dependencies and the entry point files into a smaller number of output files. For JavaScript, this often means combining multiple files into a single bundle. The bundling process may also involve code transformation and optimization, such as minification and tree shaking, to remove unused code.
* Parcel can apply various `optimizations` during the bundling process to make the resulting files as small and efficient as possible. This includes techniques like minification (removing unnecessary characters), tree shaking (eliminating unused code), and code splitting (creating separate bundles for different parts of the application).
* Parcel can also handle static assets like images, fonts, and videos. These assets are optimized and bundled as part of the build process
* After bundling and optimization, Parcel generates a set of output files that you can deploy to a web server. These files are typically placed in a dist or build directory, and they represent the final, production-ready version of your web application.
* Parcel can create different bundles for `development` and `production`. During development, it may include features like source maps and hot module replacement (HMR) to aid in debugging. For production, it applies additional optimizations to create smaller and more efficient bundles.

#### Differential Bundling
* Different bundles for different type of browsers like modern browser & legacy older browsers etc.
* It involves sending multiple versions of your code to different targets, allowing the browser to decide which one to download.
* Modern browsers support advanced JavaScript syntax like classes, arrow functions, async/await, and more, in addition to import and export syntax.
* Instead of transpiling modern syntax to older JavaScript versions, shipping it directly can reduce bundle sizes and improve load times.
* Parcel automatically generates native ES modules for modern browsers and provides fallback classic scripts for older browsers. 
* This approach drastically reduces bundle sizes for the majority of users by shipping modern syntax instead of transpiling to ES5.

#### Automatic code splitting
* Parcel supports code splitting without requiring manual configuration.
* Code splitting helps break your app into smaller bundles for faster loading by loading and caching them in parallel.
* The dynamic import() syntax, which functions as a regular import statement but returns a promise, is used to regulate code splitting. 
* This indicates that the module can be loaded asynchronously.

#### HTTP /HTTPS
* Parcel supports both HTTP, HTTPS (essential for secure communication between the client's browser and the server)
* It can serve your application over HTTPS during development. 
* Parcel can generate self-signed SSL/TLS certificates automatically for local development. 
* These certificates are used to encrypt data transmitted between the server and the client. 
* They are valid for local development but not suitable for production use.
* We can use the `--https flag` to start the server with HTTPS support. `parcel serve index.html --https`
* It's important to note that while Parcel provides convenient HTTPS support for development, 
* for production deployment, we should obtain a valid SSL/TLS certificate from a trusted certificate authority (CA) 
* and configure your production web server to use it for HTTPS.

#### Content Hashing
* It's a technique to verify the integrity of the assets, ensuring they haven't been tampered with during transmission or storage.
* During the bundling process, Parcel calculates a hash for each asset it bundles. 
* This hash is typically based on the content of the asset, and it serves as a unique identifier for that version of the asset.
* Parcel often renames the bundled assets with their hash values. This is done to ensure that if the content of an asset changes, its hash will change as well, and the browser will fetch the updated asset instead of using a cached version.
* In the HTML file(s), Parcel injects references to these hashed asset files. For example, the HTML might include links to hashed CSS and script files. This ensures that our web application loads the correct, up-to-date assets.
* By renaming assets and updating HTML references with the hash values, Parcel effectively implements a form of cache busting. Browsers are less likely to cache these assets indefinitely since the filenames change whenever the content changes.
* When a user accesses your React app, their browser fetches the HTML file and, in turn, requests the bundled assets with the hash values. Once the assets are downloaded, the browser can recalculate the hash of each asset to ensure it matches the expected hash mentioned in the HTML. If the hash doesn't match, it indicates potential tampering, and the browser will not trust the asset.
* This technique helps ensure the security and integrity of your application, as it prevents browsers from using outdated or tampered assets.

#### Tree Shaking Algorithm
* Parcel utilizes tree shaking as part of its optimization process. 
* Tree shaking is a dead code elimination technique that helps remove unused or "dead" code from your JavaScript bundles to make them smaller and more efficient. 
* The goal is to reduce the size of the final bundle that's delivered to the client.
* When Parcel processes your JavaScript code, it performs `static analysis` to determine which parts of your code are reachable and which are not. It starts from the entry point(s) of your application and traces the dependencies of each module.
* Code that is explicitly exported (e.g., functions, classes, variables) in your modules is considered as "live" or reachable code. These exports are marked as such during the analysis.
* Code that is not explicitly exported or not used as a dependency by any other part of your application is considered "dead." Parcel's tree shaking algorithm identifies and eliminates these dead code paths.
* Once the dead code is removed, Parcel proceeds with minification and bundling. It generates a smaller bundle with only the live, necessary code.
* Keep in mind that for tree shaking to work effectively, your JavaScript code should be written in a way that allows for static analysis. 
* This means that imports and exports should be statically analyzable, and there should be no dynamic or conditional imports that hinder the tree shaking process.

#### Error & Diagnostic information
* Parcel provides error and diagnostic information to help developers identify and address issues in their projects. 
* When something goes wrong during the build process or while bundling your project, Parcel.js generates error messages that provide details about the issue. These error messages are typically displayed in the terminal or command prompt, making it clear what caused the problem.
* In addition to error messages, Parcel.js may also provide diagnostic information, which includes warnings, notices, and suggestions. These diagnostics are not necessarily critical errors but are meant to inform you about potential issues or best practices.
* Parcel.js formats error and diagnostic messages to be human-readable and informative. They often include information about the file and line number where the issue occurred, a description of the problem, and sometimes suggestions for how to fix it.
* We can configure Parcel.js to log error and diagnostic information to files, making it easier to review and analyze issues, especially in larger projects or continuous integration (CI) pipelines.
```js
//Sample error
Error: Cannot find module './myModule.js' from '/path/to/project'
    at resolve (/path/to/project/node_modules/parcel-bundler/src/Resolver.js:101:15)
    at onResolve (/path/to/project/node_modules/parcel-bundler/src/WorkerAPI.js:190:15)
    at processTicksAndRejections (internal/process/task_queues.js:95:5)

//Diagnostic information
Warning: The 'esmodule' target is deprecated. Consider using 'browser' or 'module' instead.
```

## 7. Parcel Build
Parcel provides different builds for development and production.
* For building use the command `npx parcel build index.html`

#### Development Build:
* Parcel generates `source maps` for your code, which are essential for debugging. Source maps allow you to map minified and bundled code back to your original source code, making it easier to identify issues in your code.
* Development builds often include `verbose logging` and error messages to help you identify and fix issues during development.
* `No Code optimization`, minification and tree shaking are usually turned off in development builds. This keeps your code more readable and makes debugging easier.
* Includes HMR support that allows to see immediate updates in the browser as you make changes to your code
* No Asset compression, image optimization is disabled entirely in development builds to save time during the build process.

#### Production Build:
* Production builds are optimized for performance and efficiency. 
* Parcel applies aggressive code minification, tree shaking, and other optimizations to reduce bundle sizes and improve load times.
* To reduce bundle size and protect our source code, source maps are typically disabled in production builds. 
* Minified CSS and JavaScript, Optimized Assets (images, font, video)
* Caching: Parcel generates unique file names for bundles and assets in production builds, allowing browsers to cache them effectively. This reduces the need for users to re-download assets on subsequent visits.
* Error Handling: Production builds may include error handling that's more user-friendly and secure, preventing sensitive information from being exposed in error messages.
* From `package.json` remove the main: index.js file as it will conflict with parcel build.
* In the package.json it says the entry point is index.js, when we execute the parcel build command we say index.html is our entry point so it conflicts.
* Delete the dist folder if it exists
* It will take more time than the dev builds as it will minify & compress things.
* The `dist` folder will have the production ready code to be deployed to prod server.

## 8. Browser Support
We can specify which browsers are supported by our App.
* browserlist package is already part of Parcel that helps us doing that.
* It needs some configuration though on `package.json` file
* The below configuration will ensure last 2 versions of chrome & firefox are supported.
```console
"browserlist": [
    "last 2 Chrome version",
    "last 2 Firefox version"
  ]
```
* It might work in other browsers, however if we specify then definitely it will support
* Go to browserlist site and check which versions cover what percentage of users
* If it's a govt website then it should support old browsers also.


React doesn't make the app faster, it's the bundler Parcel or anything else that uses tree shaking, minification etc to make the react app faster.

## Reference 
* https://parceljs.org/
* https://browserslist.dev/?q=bGFzdCAyIHZlcnNpb25z