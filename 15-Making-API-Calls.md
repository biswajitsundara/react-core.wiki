## 1. Making API calls
We can make API calls in the `componentDidMount` life cycle method.
* We can make componentDidMount life cycle method as `async`
* If we recall, we can't make the useEffect as async in functional components.
* There's another life cycle method `componentDidUpdate` it's called after the component is updated.
* So here how it executes

```console
  ---- MOUNTING ----
  Constructor is called (sets the dummay data)
  Render is called (with dummy data)
       - HTML is loaded on screen with dummy data
  Component Didmount is called
       - the API call is made
       - this.setState sets the state with actual data

 ---- UPDATE ------
   When the state changes, update cycle is invoked
   Render method is called again (but with actual data)
        - HTML is loaded with actual data
   component did update is called.
```

```js
import React from "react";

class Profile extends React.Component {
  constructor() {
    super();
    this.state = {
      userInfo: {
        name: "dummy name",
        location: "default"
      },
    };
  }

  async componentDidMount() {
    const data = await fetch("https://api.github.com/users/biswajitsundara");
    const info = await data.json();

    this.setState({
      userInfo: info,
    });
  }

  componentDidUpdate(){
    console.log('Component did update is called.')
  }

  render() {
    debugger
    const { name, location, avatar_url} = this.state.userInfo;
    return (
      <>
        <img src={avatar_url} alt="profile_photo" />
        <h2>{name}</h2>
        <p>{location}</p>
      </>
    );
  }
}

export default Profile;
```