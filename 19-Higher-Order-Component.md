Higher Order Component (HOC) is a design pattern that allows us to reuse component logic.
* It is not a built-in feature of React but rather a pattern that's used to increase reusability
* HOCs are functions that take one component and return another component with additional props or behavior.
* The main purpose of HOCs is to make it easier to share code between components and add features like data fetching, state management, authentication, and more to multiple components without duplicating code.
* They promote reusability and maintainability in React applications.

## Higher Order Component
* This `withPromotedLabel` is a higher order component
* It takes an component as input => Then returns the enhanced component
* Here it takes the `ProductCard` component and returns another component with `promoted label`

```js
const withPromotedLabel = (ProductCard) => {
  return (cardData) => {
    return (
      <div className="promoted-card">
        <label className="promoted-label">Promoted</label>
        <ProductCard {...cardData}/>
      </div>
    );
  };
};

export default withPromotedLabel;
```

## Product Card
* We create a Product component that represents a specific product's details. 
* We then use the withPromotedLabel HOC to wrap the Product component and add the label on it.
```js
const ProductCard = (props) => {

  const {title, price, image, description} = props.cardData;
  return (
    <div className="product-card">
      <div className="product-card-image">
        <img src={image} alt={title} className="card-image"/>
      </div>
      <div className="product-card-details">
        <h2>{title}</h2>
        <p>{description}</p>
        <p>${price}</p>
        <button onClick={()=>console.log('Add to cart button is clicked')}>Add To Cart</button>
      </div>
    </div>
  );
};

export default ProductCard;
```
## The App
```js
import withPromotedLabel from "./withPromotedLabel";
import ProductCard from "./ProductCard";
import './Style.css'

const PromotedApp = () => {
  const PromotedProductCard = withPromotedLabel(ProductCard);

  const cardData = [
    {
      title: "Wabi Sabi",
      description: "Regular Sleeve",
      price: "699",
      image:
        "https://nobero.com/cdn/shop/products/wabi-sabi_dcccd9a1-d30b-4539-8ec1-3a470cda8fe9.jpg?v=1676699678&width=360",  
    },
    {
      title: "Atom Half Sleeve Tshirt",
      description: "Round Neck",
      price: "599",
      image:
        "https://fourthdimensionclub.in/cdn/shop/products/ezgif.com-resize_ea53f38f-0b5b-431d-af91-833ee11efb0e.jpg?v=1695661581&width=900",
    },
  ];

  return (
    <div className="product-list">
      <PromotedProductCard cardData={cardData[0]} />
      <ProductCard cardData={cardData[1]} />
    </div>
  );
};

export default PromotedApp;
```
