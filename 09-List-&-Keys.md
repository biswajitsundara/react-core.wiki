We can display a collection of data, such as an array of items, by mapping over the data and rendering components for each item in the collection. 

## 1. Create A component
Let's create a component that will represent each item in the collection. 
* For example, let's call it `ListItem`
```js
const ListItem = ({item}) => {
  return (
    <div>
      <h1>{item.title}</h1>
      <p>{item.author}</p>
      <p>{item.desc}</p>
    </div>
  );
};

export default ListItem;
```
## 2. Use Map Function
* In the parent component, use the map function to iterate over the data array 
* and create a list of ListItem components for each item.
* Similarly we can render list of cards by using a card component.
```js
//Parent
import ListItem from "./ListItem";

const List = () => {
  const blogs = [
    {
      title: "How to cook food",
      author: "Mark",
      desc: "cooking is simple",
    },
    {
      title: "How to walk",
      author: "Bis",
      desc: "walk on your legs",
    },
  ];

  return (
    <>
      {blogs.map((blog) => (
        <ListItem item={blog} />
      ))}
    </>
  );
};

export default List;
```
```js
const ListItem = ({item}) => {
  return (
    <div>
      <h1>{item.title}</h1>
      <p>{item.author}</p>
      <p>{item.desc}</p>
    </div>
  );
};

export default ListItem;
```

## 3. Usage of key
In the above example we will observe a console warning `Each child in a list should have a unique "key" prop.`
* When there's a component tree, like a parent and under the parent, a bunch of children
* Then we will have a list of children at the same level, and they need to have a unique key
* Let's say in future a new item/card comes, then react needs to insert the card
* If the key is not there then react won't know in which position it needs to insert the card
* So it will rerender all the children cards which is an expensive operation 

```console
          0

0       0    0    0
(id=1)  2    3    4
```
* Lets say we have children with `id= 1, 2, 3, 4`
* Then a new element comes with `id=xyz`
* If we have infinite scroll, thousands of data, the re rendering whole thing will be really bad
* So react already knows `id= 1234` are on the UI, so it will render only `xyz`
* This is really important optimization
* `key={index}` works but react recommends not to use it
```js
const List = () => {
  const blogs = [
    {
      key: 123,
      title: "How to cook food",
      author: "Mark",
      desc: "cooking is simple",
    },
    {
      key: 345,
      title: "How to walk",
      author: "Bis",
      desc: "walk on your legs",
    },
  ];

  return (
    <>
      {blogs.map((blog) => (
        <ListItem key={blog.id} item={blog} />
      ))}
    </>
  );
};
```

## Reference
* https://legacy.reactjs.org/docs/lists-and-keys.html
* https://robinpokorny.com/blog/index-as-a-key-is-an-anti-pattern/