# Application State with Redux

Redux is an extra layer on React.

Redux requires managing 3 separate aspects into something called a "Store"
  - State
  - Reducers
  - Actions (methods)

* The Store is where the application state is kept. And the store identifies the reducers and middleware that are needed.
* The reducer manages a part of a larger application, an example could be a reducer that manages the shopping cart of an application.
* Actions with a payload are dispatched by redux like events.  When an action is dispatched and reducer responses

```js
// actions.js
const newCart = customer => {
  return {
    type: 'INITIALIZE',
    payload: customer,
  };
};
```
The store looks like this:
```js
import { createStore, combineReducers, applyMiddleware } from 'redux';

import cartReducer from './reducers/cart.js';

let reducers = combineReducers({
  cart: cartReducer,
});

export default () => createStore(reducers);
```


```JS
import { connect } from 'react-redux';
```

- Videos
  - [Dan Abramov Redux Tutorials](https://egghead.io/courses/getting-started-with-redux)
- Bookmark/Skim
  - [worlds easiest guide to redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
    - Redux is like a bank, the Redux Store is the bank vault and the state is the money kept safe in the store.
    - The action is your intent when entering the bank, and what you intend to do is the actions type "withdraw money" for example
    - The reducer is the cashier, you let the reducer know the action you want to have performed on your behalf.
  - testing with redux and enzyme
  - testing reducers
  - Redux Docs
  - enzyme-redux npm module
  - middleware tests with a mock store

[canvas Read Class 36](https://canvas.instructure.com/courses/1812007/discussion_topics/8373807)