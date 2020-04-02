# Redux - Additional Topics

Redux has a lot of boilerplate and everyone will probably set up differently.  There will be different file and directory names, reducer and action styles, and how data is modeled in the reducer.

Redux toolkit is a framework to help organize this, it is a Simple, Opinionated, powerful and effective.  

To install run `npm install @reduxjs/toolkit`

How to convert the store to the Use configureStore
```js
import React from "react";
import { render } from "react-dom";
-import { createStore } from "redux";
+import { configureStore } from "@reduxjs/toolkit";
import { Provider } from "react-redux";
import App from "./components/App";
import rootReducer from "./reducers";

- const store = createStore(rootReducer);
+ const store = configureStore({
+   reducer: rootReducer,
+});
```

- [redux-toolkit tutorials](https://redux-toolkit.js.org/tutorials/intermediate-tutorial)
