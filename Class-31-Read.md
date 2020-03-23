# Hooks API

- React hooks are javascript functions that make it easier to create and manage state functional components.
- Hooks functions are named with the `use` prefix, hooks are called at the top level(not inside loops, conditions, or nested functions), only call Hooks fro React components.
- ##Built in Hooks##
  - `useState()` - returns a state variable and settlerFunction.  Like `const [clicks, setClicks] = useState(0)`
  - How it works
    - The functions name is camel-cased the `statevariable` with `set` in front: ie `setClicks`.
    - The setter function can be called to set the state variables value: ie `setClicks(4)`.
