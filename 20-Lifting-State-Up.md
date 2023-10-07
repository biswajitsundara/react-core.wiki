"Lifting state up" is a common pattern in React where you move the state of a component higher up the component tree.
* This pattern is used to share and synchronize data between sibling or descendant components.
* So we will move the states from child to parent component and then other Childs under the parent can consume the state
* When one child component updates the shared state, the changes are reflected in other child components as well.

## Steps how it works
* Identify Shared Data - determine what states to be shared.
* Move State to a Common Ancestor - Move states to parent, ancestor and provide state updating functions. This will be the source of truth.
* Pass State as Props - Pass the state data and state-updating functions down to the child components as props.
* Handle State Updates - When a child component needs to update the shared state, it should call the state-updating function provided by the common ancestor. This function will update the state in the common ancestor, causing re-renders in the relevant child components.

## Task Card Example
Let's say we have a card container where we display number of pending tasks
* And inside the container we have individual task cards.
* When we click on complete task button on any task card, we need to update the pending task count in the container
* So we will have to lift the state up from the card to the card container
```js
import TaskCard from "./TaskCard";
import "./Style.css";
import { useState, useEffect } from "react";

const TaskCardContainer = () => {
  const taskData = [
    {
      name: "Client Presentation",
      desc: "Make sure to work on the powerpoint",
      category: "Critical",
      status: "Pending",
    },
    {
      name: "Send email to CEO",
      desc: "Make sure to include the deadline",
      category: "Reminder",
      status: "Pending",
    },
  ];

  const [completeCount, setCompleteCount] = useState({
    Card1: "Pending",
    Card2: "Pending",
  });

  const [pendingTasks, setPendingTasks] = useState();

  useEffect(() => {
    const countPendingTasks = () => {
      const completeStatus = Object.values(completeCount);
      const pendingStatus = completeStatus.filter(
        (status) => status === "Pending"
      );
      setPendingTasks(pendingStatus.length);
    };

    countPendingTasks();
  }, [completeCount]);

  const handleComplete = (cardname) => {
    setCompleteCount((prevStatus) => ({
      ...prevStatus,
      [cardname]: "Complete",
    }));
  };

  return (
    <div className="task-container">
      <div className="task-heading">
        <h1>Total Pending Tasks {pendingTasks}</h1>
      </div>

      <div className="card-list">
        <TaskCard
          taskData={taskData[0]}
          completeStatus={completeCount.Card1}
          onComplete={() => handleComplete("Card1")}
        />
        <TaskCard
          taskData={taskData[1]}
          completeStatus={completeCount.Card2}
          onComplete={() => handleComplete("Card2")}
        />
      </div>
    </div>
  );
};

export default TaskCardContainer;
```
```js
import "./Style.css";

const TaskCard = (props) => {
  const { name, desc, category } = props.taskData;
  const { completeStatus, onComplete } = props;
  return (
    <div className="task-card">
      <h3>{name}</h3>
      <p className="chip">{completeStatus}</p>
      <p>{desc}</p>
      <p>{category}</p>

      <button
        disabled={completeStatus === "Complete"}
        onClick={() => onComplete()}
      >
        Complete
      </button>
    </div>
  );
};

export default TaskCard;
```
```js
import TaskCardContainer from "./TaskCardContainer";

const LiftApp = () => {
    return ( <TaskCardContainer />);
}
 
export default LiftApp;
```

## Summary
* Here the `TaskCard` component is called controlled component as it's controlled by the parent component `TaskCardContainer`
* If the TaskCard component will have it's own state and won't lift the state to parent, then it will be called uncontrolled component.
* Because if the child has it's own state and controls itself then it's uncontrolled
* Or if the parent controls the state of the children then the children become controlled components.
* We can have a scenario `Restaurant Category` component lifts the state to parent `Restaurant Menu`
* So that the parent component can control the expand and collapse of the restaurant category accordions.

## Reference
https://react.dev/learn/sharing-state-between-components
