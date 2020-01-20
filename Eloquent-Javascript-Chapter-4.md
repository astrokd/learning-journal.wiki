[Data Structures: Objects and Arrays; Chap 4](https://eloquentjavascript.net/04_data.html)

**Properties**
> The two main ways to access properties in JavaScript are with a dot and with square brackets. Both value.x and value[x] access a property on value—but not necessarily the same property.

When using the **dot** the word after the dot is the literal name of the property.  

When using **brackets** the expression between the brackets is evaluated to get the property name.

For example array.length vs array["length"].

**Methods**
> Properties that contain functions are generally called methods of the value they belong to, as in “toUpperCase is a method of a string”.

**Objects**
> Values of the type object are arbitrary collections of properties.

Using **braces** is one to create objects.
```javascript
let day1 = {
  squirrel: false,
  events: ["work", "touched tree"]
};
```
Properties in an object can be assigned with the = operator, if the property doesn't exist it is created.