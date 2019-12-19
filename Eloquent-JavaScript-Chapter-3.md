### Chap 3

[Chapter 3 webpage](https://eloquentjavascript.net/03_functions.html)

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

The **function** keyword when used at the start of a statement is a slightly shorter way to create a function.

``` javascript
function square(x) {
  return x * x;
}
```

