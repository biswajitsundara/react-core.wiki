We can optimize our react app using below approaches
* Modular Approach
* Lazy loading

## 1. Modular Approach
* This approach offers several benefits such as ease of unit testing and maintenance.
* It adheres to the principle of single responsibility, and promotes reusability.
* E.g If we observe data is not loading then we will debug only the part where we are fetching the data

#### Custom Hook 
* `Custom hooks` help in creating single responsibility modular design
* E.g We can create a custom hook to `fetchData` from API, check online/offline status etc.
* Then we can reuse the custom hook anywhere.
* We can separate the concerns like fetching data & displaying data in two separate areas.
* When we design custom hook, we need to think, what is the input & output?
* React hooks don't necessarily have to start with the `use` prefix, although it is highly recommended to do so. 
* While some linters may throw errors for hooks without the "use" prefix, 
* using it consistently helps developers easily identify that a function is indeed a hook. 
* This naming convention contributes to code clarity and maintainability.

## 2. Lazy Loading
* Navigate to the network tab and click on `js`(JavaScript) button
* Reload the application.
* We will notice a large JS file containing all the code.
* However, there's a more efficient approach available: breaking down the application code into smaller logical units.
* This process is commonly referred to as code splitting, chunking, dynamic bundling, or lazy loading.
#### Scenario
* If our application includes a grocery business section with numerous subcomponents
* We may want to optimize the initial load by not loading grocery component, and load only when the user goes there
* We can achieve this by using React's `lazy` function along with the import statement as follows
```js
import React, {lazy} from "react";
const Grocery = lazy(() => import("./src/components/grocery/Grocery"));

//instead of
import Grocery from "./src/components/grocery/Grocery"
```
* This code dynamically loads the Grocery component and its dependencies when it is actually needed, 
* rather than loading it during the initial app load.
* Go to the "Networks" tab in your browser's developer tools.
* Refresh the browser, you will observe a single JavaScript bundle being loaded.
* When you click on the "Grocery" menu, another JavaScript bundle specific to the grocery section will be loaded.
* However, an issue may arise as React searches for the bundle file upon menu click but doesn't find it, resulting in an error. 
* React's quick nature is a factor here.
* Another concept called "suspense" comes into play
```js
import React, {Suspense, lazy} from "react";
{
   path: "/grocery",
   element: <Suspense fallback={<h1>Loading..</h1>}><Grocery /></Suspense>,
},
```
* Change the throttling to `slow 3G` otherwise the suspense fallback UI won't be noticeable
* It will load the fallback UI i.e `Loading..` when the component bundle is not available initially and then the Grocery component, there won't be any error
* All the code isn't loaded during the initial render; instead, it loads when requested, optimizing performance.
* This lazy loading approach can also be applied to other components like "About" component for further performance enhancements.

