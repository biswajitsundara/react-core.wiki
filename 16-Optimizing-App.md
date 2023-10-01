We can optimize our react app using below approaches
* Modular Approach
* Lazy loading

## Modular Approach
* This approach offers several benefits such as ease of unit testing and maintenance.
* It adheres to the principle of single responsibility, and promotes reusability.
* E.g If we observe data is not loading then we will debug only the part where we are fetching the data
* `Custom hooks` help in creating single responsibility modular design
* E.g We can create a custom hook to `fetchData` from API, check online/offline status etc.
* Then we can reuse the custom hook anywhere.
* We can separate the concerns like fetching data & displaying data in two separate areas.
* When we design custom hook, we need to think, what is the input & output?
* React hooks don't necessarily have to start with the `use` prefix, although it is highly recommended to do so. 
* While some linters may throw errors for hooks without the "use" prefix, 
* using it consistently helps developers easily identify that a function is indeed a hook. 
* This naming convention contributes to code clarity and maintainability.

## Lazy Loading
* Navigate to the network tab and select the JavaScript section.
* Reload the application.
* We will notice a large JS file containing all the code.
* However, there's a more efficient approach available: breaking down your application code into smaller logical units.
* This process is commonly referred to as code splitting, chunking, dynamic bundling, or lazy loading.
#### Scenario
* If our application includes a grocery business section with numerous subcomponents
* We may want to optimize the initial load by only loading the grocery-related components when the customer navigates to that section. 
* You can achieve this by using React's `lazy` function along with the import statement as follows
```js
import React, {lazy} from "react";
const Grocery = lazy(() => import("./src/components/grocery/Grocery"));
```