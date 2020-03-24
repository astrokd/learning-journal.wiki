# Custom Hooks
[Class 32 discussion md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-32/DISCUSSION.md)

- What are Custom Hooks?
  - custom-built functions that become react hooks
  - Share functionality but not state
  - Takes advantage of the useEffect lifecycle
- Use cases - makes things DRY
  - handle forms
  - pre-fetch data
  - connect to service
- How to use
  - name `useXXXXX`
  - use data or functions
  - import into components
 
**use-food-hook.js**
```js
export default function useFoodHook(hungry) {
  let food = 'cookies';
  return hungry ? food : null;
}
```
my-component.js
```js
import useFeedme from 'use-food-hook.js';
function myComponent() {
  const food = useFeedMe(true);
  return <div>{food}</div>
}
```

- Authoring
  - [custom hooks - all you need to know](https://www.telerik.com/blogs/everything-you-need-to-create-a-custom-react-hook)
  - [async hooks](https://dev.to/vinodchauhan7/react-hooks-with-async-await-1n9g)
  - [useReducer Hook](https://reactjs.org/docs/hooks-reference.html#usereducer)
  - [react custom hooks](https://reactjs.org/docs/hooks-custom.html)
- Hooks Lists/Collections
  - [use hooks](https://usehooks.com/)
  - [hooks list](https://github.com/rehooks/awesome-react-hooks)
  - [10 essential react hooks](https://blog.bitsrc.io/10-react-custom-hooks-you-should-have-in-your-toolbox-aa27d3f5564d)

