# Application State with Redux

Redux is an extra layer on React.

Redux requires managing 3 separate aspects into something called a "Store"
  - State
  - Reducers
  - Actions (methods)

* The Store is where the application state is kept. And the store identifies the reducers and middleware that are needed.
* The reducer manages a part of a larger application, an example could be a reducer that manages the shopping cart of an application.
* Actions with a payload are dispatched by redux like events.  When an action is dispatched and reducer responses

```JS
import { connect } from 'react-redux';
```

