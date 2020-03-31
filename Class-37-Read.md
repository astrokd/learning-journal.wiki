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
Then any component can use those reducers in the store.
```JS
import * as actions from "../../store/todo.store.js";
import * as itemActions from "../../store/item.store.js";

const mapStateToProps = state => ({
  todo: state.todo,
  item: state.item,
});

const mapDispatchToProps = (dispatch, getState) => ({
  deleteItem: id => dispatch(actions.deleteItem(id)),
  hideDetails: id => dispatch(itemActions.hideDetails()),
});
```

Each **reducer** manages only one part of the state.

Each reducer has it's own actions and creators

- Videos
  - [Multiple Reducers Example](https://www.youtube.com/watch?v=gBER4Or86hE)
- Bookmark/Skim
  - [Redux Docs: Using Combined Reducers](https://redux.js.org/recipes/structuring-reducers/using-combinereducers/)
  - [Redux Docs: Combined Reducer Syntax](https://redux.js.org/api/combinereducers/)
