[https://github.com/codefellows/seattle-javascript-401d34/tree/master/class-28](https://github.com/codefellows/seattle-javascript-401d34/tree/master/class-28)

# Props and State

## Forms and Inputs

When a user interacts with an input an `onChange` event handles change to a form containers (aka parent components) state.

Props in react JSX are properties passed to components, props can be data or functions, prop data flow is oneway, 

- [Understanding React setState](https://css-tricks.com/understanding-react-setstate/)
  - Update to a component state should be done using setState()
  - You can pass an object or a function to setState()
  - Pass a function when you can to update state multiple times
  - Do not depend on this.state immediately after calling setState() and make use of the updater function instead.
- [https://reactjs.org/docs/components-and-props.html](https://reactjs.org/docs/components-and-props.html)
  - All React components must act like pure functions with respect to their props.
