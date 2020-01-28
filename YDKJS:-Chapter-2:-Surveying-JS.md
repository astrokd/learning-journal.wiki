[Chapter 2: Surveying JS](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/get-started/ch2.md)

### Each File is a Program
> Regardless of which code organization pattern (and loading mechanism) is used for a file (standalone or module), you should still think of each file as its own (mini) program, which may then cooperate with other (mini) programs to perform the functions of your overall application.

### Values
> Values come in two forms in JS: **primitive** and **object**.

**Strings** can be defined with double quotes `"`, single quotes `'`, or or back-ticks `` ` ``(for use with expressions).

**Boolean** are define with either a `true` or `false`.

**Numbers** are defined with numbers like `123`.

There are also two other primitives which describe the absence of value `null` `undefined`.

Another primitive is a special-purpose value called symbol, typically used in low-level code such as in libraries and frameworks.

### Arrays And Objects
**Objects** are the other value type in JS. **Arrays** are a special type of object of ordered and numerically indexed list.

JS arrays;
> can hold any value type, either primitive or object (including other arrays).

JS Objects are; 
> an unordered, keyed collection of any various values.

### Value Type Determination
The `typeof` operator tells you the built-in type, primitive or object. Note null and arrays return object here.

### Declaring and Using Variables
Variables are containers for values.

- `var` is one identifier to declare a variable.
- `let` declares a variable with block scoping.
- `const` like let with limited scope but cannot be re-assigned.

There are other ways to declare variables in JS.  Functions name and arguments are declared variables, the argument variables scope is only inside the function while the functions scope is outside the function.  And the catch clause declares a variable.

### Functions

Functions can be **declared** with a **function** definition like this;
```javascript
function awesomeFunction(coolThings) {
    // ..
    return amazingStuff;
}
```
Functions can also be defined with a function expressions like this;
```javascript
var awesomeFunction = function(coolThings) {
    // ..
    return amazingStuff;
};
```
Treating functions as values allow JS to support the functional programming pattern.  

Functions in JS can receive any number of parameters from none upward.  Functions can also return a value with the **return** keyword.  Functions can be assigned as properties of an object.

### Comparisons
The strict equality operator `===` (aka triple-equals) compares the value and the type.  So type conversion is not allowed during comparisons using this operator.  But strict equals doesn't report true when comparing `NaN` to `NaN`.  For scenarios like this `Number.isNaN(...)` or `Object.is(...)` can be used to make better comparisons.  When comparing objects strictly equal will always return false this is because. For example;

```javascript
var x = [ 1, 2, 3 ];

// assignment is by reference-copy, so
// y references the *same* array as x,
// not another copy of it.
var y = x;

y === x;              // true
y === [ 1, 2, 3 ];    // false
x === [ 1, 2, 3 ];    // false 
[ 1, 2, 3 ] === [ 1, 2, 3 ];    // false
```
> The array structure and contents don't matter in this comparison, only the **reference identity**.

Comparison of two identical arrays or objects would be called "structural equality" and JS doesn't provide this because of the complexity and corner cases.

#### Coercive Comparisons
The "loose equality" operator `==` (aka double-equals) compares the value and allows coercion of type to help this happen, this could also be called "coercive equality".

```javascript
42 == "42";             // true
1 == true;              // true
```
The `==` operator prefers primitive and numeric comparisons and will convert to them when ever possible.  The comparison operators `<`, `>`, `<=`, and `>=` will also allow coercion first if the types differ.  All these operators perform strict comparison if the types being compared already match.

### How We Organize in JS


