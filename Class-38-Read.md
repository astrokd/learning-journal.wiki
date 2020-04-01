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
