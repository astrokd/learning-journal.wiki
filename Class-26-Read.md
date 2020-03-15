# Component Based UI
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-26/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-26/DISCUSSION.md)

React is a Component-based UI system, with it you can build your apps UI.

- [react hello world](https://reactjs.org/docs/hello-world.html)

Basic Hello World, Javascript
```javascript
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```
Basic Hello World, HTML
```HTML
<div id="root"></div>
```
[CodePen hello world](https://codepen.io/astrokd/pen/KKpRzQz)

- [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)

JSX is a syntax extension of JavaScript
```javascript
const element = <h1>Hello, world!</h1>;
```
React doesn't require JSX but it is helpful when working with UI inside JS code.

You can embed expressions
```javascript
const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
