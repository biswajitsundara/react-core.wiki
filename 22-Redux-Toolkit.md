## 1. Create a Redux slice 
* Create a redux slice using `createSlice` to define the reducer and action creators
```js
import { createSlice } from "@reduxjs/toolkit";

const cartSlice = createSlice({
  name: "cart",

  initialState: {
    items: [],
  },

  reducers: {
    addItem: (state, action) => {
      state.items.push(action.payload);
    },
  },
});

export const { addItem } = cartSlice.actions;
export default cartSlice.reducer;
```

## 2. Configure the Redux store
* Configure the Redux store using `configureStore`
* The configure store comes from redux toolkit
```js
import { configureStore } from "@reduxjs/toolkit";
import cartSlice from "./CartSlice";

const store = configureStore({
    reducer: cartSlice
})

export default store;
```

## 3. Product List Component
```js
import { useDispatch } from "react-redux";
import { addItem } from "../CartStore/CartSlice";
import { products } from "../data/data";

const ProductList = () => {
  const dispatch = useDispatch();

  const handleAdd = (item) => {
    dispatch(addItem(item));
  };

  return (
    <div className="product-list">
      <h1>Product List</h1>
      {products.map((product) => (
        <li className="item" key={product.id}>
          {product.name} - {product.price}{" "}
          <button className="add-to-cart" onClick={() => handleAdd(product)}>
            ADD
          </button>
        </li>
      ))}
    </div>
  );
};

export default ProductList;
```

## 4. Cart Component
```js
import { useSelector } from "react-redux";

const Cart = () => {
  const cartItems = useSelector((state) => state.items);
  return (
    <div className="cart">
      <h1>Cart {cartItems.length}</h1>
      {cartItems.map((item) => (
        <p key={item.id}>{item?.name}</p>
      ))}
    </div>
  );
};

export default Cart;
```

## 5. The App
* The `Provider` comes from react-redux

```js
import ProductList from "./Components/ProductList";
import Cart from "./Components/Cart";
import "./CartApp.css";
import { Provider } from "react-redux";
import store from "./CartStore/CartStore";

const AppCart = () => {
  return (
    <Provider store={store}>
      <div className="app-cart">
        <ProductList />
        <Cart />
      </div>
    </Provider>
  );
};

export default AppCart;
```