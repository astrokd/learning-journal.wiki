# Redux - Combined Reducers

Combined reducers is pulling in more than one reducer from a source.
```JS
import todoReducer from './todo.store.js';
import itemReducer from './item.store.js';

let reducers = combineReducers({
  todo: todoReducer,
  item: itemReducer,
});
```