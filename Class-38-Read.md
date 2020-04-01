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


