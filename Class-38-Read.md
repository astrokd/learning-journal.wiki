# Redux - Asynchronous Actions

### Thunking for Data

Normal action generators
```js
const get = (payload) => {
  return {
    type: 'GET',
    payload: payload
  }
}
```

But sometimes you need to have an action do something asynchronous before dispatching it to the reducer. Here you dispatch a function from your action rather than a object.
```js
let api = 'https://api.mockable.io/api/v1/stuff';

export const get = () => dispatch => {
  return utils.fetchData(api).then(records => {
    dispatch(getAction(records));
  });
};

const getAction = payload => {
  return {
    type: 'GET',
    payload: payload,
  };
};
```
**Thunk** is special redux middleware which inspects dispatched actions and either lets it through or processes the function then dispatches it.

Thunk middleware
```js
export default store => next => action =>
  typeof action === 'function'
    ? action(store.dispatch, store.getState)
    : next(action);
```



- Bookmark/Skim
  - [async actions](https://redux.js.org/advanced/asyncactions)
  - [thunk middleware](https://github.com/reduxjs/redux-thunk)
  - [redux thunk](https://alligator.io/redux/redux-thunk/)
  - [suspense](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8) (alpha/beta)

