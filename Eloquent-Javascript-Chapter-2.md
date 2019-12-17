### Chap 2
[Chapter 2 webpage](https://eloquentjavascript.net/02_program_structure.html)

**Expressions** are fragments of code that produce a value, they can also be thought of a sentence fragment.

**Statements** correspond to a full sentence and often will have a semicolon after them.

**Programs** are a list of statements.

**Bindings** or _variables_ are used to assign and remember values.

Valid names for bindings are anything as long is it doesn't start with a digit and isn't a keyword, the $ and _ are valid special characters but nothing else.

An **environment** is a collection of bindings, there are default bindings in any environment that are part of the language standard.  A lot of these binds are _functions_.

A **Function** is a piece of a program wrapped in a value.

Executing a function is called _invoking_, _calling_ or _applying_ it.  Values given to a functions are called _arguments_.

Some functions product **side effects** like writing text to screen, others produce a value this is said to _return_ a value. Anything that produces a value is an expression.

_Conditional Execution_ is created with the if keyword.

_Looping control flow_ allows us to repeat code with a new program state.

The **while** loop keeps entering the statement as long as an expression produces true.

The **do** loop is like a while loop except it always executes its statement at least once.

The **for** loop is a shorter and a more comprehensive form of other loops.

The _break_ statement immediately jumps out of a loop.

The _continue_ keyword immediately ends the current loop body and begins the next iteration.

The **switch** construct is similar to a chain of _if/else if_ statements but is consider awkward, break statements must be placed after all case statements.

Summary
> You now know that a program is built out of statements, which themselves sometimes contain more statements. Statements tend to contain expressions, which themselves can be built out of smaller expressions.

