### Chap 3

[Chapter 3 webpage](https://eloquentjavascript.net/03_functions.html)

A function definition is a binding where the value of the binding is a function.

``` javascript
const square = function(x) {
  return x * x;
};
```

**Bindings** have **scope**, which is the part of the program that the binding is visible.  A code block can see all the bindings that are local scopes that contain it.

Function bindings simply act as a name for a block of code but can also act like a value and be redefined after being declared.

``` javascript
let launchMissiles = function() {
 missileSystem.launch("now");
};
if (safeMode) {
  launchMissiles = function() {/* do nothing */};
}
```

The **function** keyword when used at the start of a statement is a slightly shorter way to create a function.  This is called a function _declaration_.

``` javascript
function square(x) {
  return x * x;
}
```
Function declarations are not part of the typical top-to-bottom flow control.  They are moved to the top of their scope.

The **arrow function** ( => ) is a third notation for functions, the purpose for arrow function is mostly to enable writing small function expressions in a less verbose way.

The **call stack** is where the computer stores the current context of a flow control.  When a function is called it is placed on top of the stack.  When a function returns it is removed from the stack.

Function arguments in Javascript are extremely flexible.  If you provide too many parameters in a function call the extras are ignored.  If you write the = operator after a parameter followed by an expression the value will replace the argument if no parameter is provided.

A function that references bindings from local scopes around it is called a **closure**.  A good way to think of functions as containing both the code in the body and the environment in which they are created.

```javascript
function multiplier(factor) {
  return number => number * factor;
}

let twice = multiplier(3);
console.log(twice(4));
// → 10
```

A function that calls itself is called **recursive**.  Recursion is generally slower than a loop but some programs deal with complex concepts that is makes sense to give up efficiency from a more user friendly style.  But recursion isn't always an inefficient alternative to looping, sometimes it is the only way to explore several branches of a process.

```javascript
function power(base, exponent) {
  if (exponent == 0) {
    return 1;
  } else {
    return base * power(base, exponent - 1);
  }
}

console.log(power(2, 4));
```

In general there are two reasons to create functions.  One, you find yourself writing similar code multiple times, instead of doing that you take the repeated code put it in a function and give a good name.  Two, you need some functionality and are sure it will need it's own function but you haven't written the code yet.

Functions can be named for their return value or their side effect.  A **pure** function is a value producing function that does have or use side effects.  It doesn't use global variables and when called with the same arguments it always returns the same value.

### Summary

``` Javascript
// Define f to hold a function value
const f = function(a) {
  console.log(a + 2);
};

// Declare g to be a function
function g(a, b) {
  return a * b * 3.5;
}

// A less verbose function value
let h = a => a % 3;
```


