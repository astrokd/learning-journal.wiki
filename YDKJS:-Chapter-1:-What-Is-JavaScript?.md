[What is JavaScript](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/get-started/ch1.md)


Not Java and not really a scripting language.  Can be abbreviated with just JS and is spec'd by ECMAScript and the latest revision is 2019 so it can also me abbreviated with ES2019.

> All major browsers and device makers have committed to keeping their JS implementations compliant with this one central specification. Of course, engines implement features at different times. But it should never be the case that the v8 engine (Chrome's JS engine) implements a specified feature differently or incompatibly as compared to the SpiderMonkey engine (Mozilla's JS engine).

Changes to the are handled by steering committee called TC39.  Proposals are managed in the open on TC39 Github repo.

### The Web Rules Everything About (JS)

Changes to JS are dictated by the web.

Some code in JS JS is not spec'd in JS, like;
```javascript
alert("Hello, JS!");
```
It and other functions exist by consensus in all Web JS environments.

Developer tools don't always show native JS behavior, code will not always be handled as it would be in the JS engine.

### Many Faces

JS has multiple code patterns or paradigms.  The typical paradigms of Procedural, Object Oriented, and Functional all exist in JS.

### Backwards & Forwards

JS is backwards compatible but not forwards.  

> Backwards compatibility means that once something is accepted as valid JS, there will not be a future change to the language that causes that code to become invalid JS. 

HTML and CSS are forward compatible since code with new features in an old browser is just skipped over.  but HTML and CSS are not backward compatible, old code will probably not work in a new browser.  Skipping statements is not something a programming language can do.

## Gaps

### Jumping
For code that is new and incompatible syntax the solution is using a tool to convert it from one form to another, aka a transpiling.  It is recommended to use the latest version of JS and transpile your code to work in older environments.
### Filing
If a forwards-compatibility issue is related to a missing API the common solution is to provide a definition for the missing API that stands in for older environments, this oattern is called a polyfill (aka shim).

> Transpilation and polyfilling are two highly effective techniques for addressing that gap between code that uses the latest stable features in the language and the old environments a site or application needs to still support.

### What's In an Interpretation?
Programming languages are thought of as either **interpreted** or **scripted**.  Interpreted is considered superior because they are **compiled**.  Compiled languages are converted to a binary from source code, and before being compiled they are **parsed** for errors.
JS is a parsed language, errors are checked for before execution.  And JS is converted to a optimized form before execution.
> I think it's clear that in spirit, if not in practice, **JS is a compiled language**.

### Web Assembly (WASM)
Performance has driven JS evolution.  WASM creates a way for non-JS programs to be converted to a form that a JS engine can run.  WASM converted code is a form that is like Assembly and is skipping the typical JS parsing/compilation.  Therefor it is fast and allows for features that are not or not yet in JS.

### Strictly Speaking
```javascript
"use strict";
```
Strict mode is like a linter in that it throughs early errors and is meant to remind you how JS should be written for high quality and best performance.  nothing is allowed before the strict mode declaration except whitespace and comments or it will be rendered useless.  
> ... more/most new JS code being written using the ES6 module format. ES6 modules assume strict mode, so all code in such files is automatically defaulted to strict mode.

### Defined
> JS is an implementation of the ECMAScript standard (version ES2019 as of this writing), which is guided by the TC39 committee and hosted by ECMA. It runs in browsers and other JS environments such as Node.js.

> JS is a multi-paradigm language, meaning the syntax and capabilities allow a developer to mix and match (and bend and reshape!) concepts from various major paradigms, such as procedural, object-oriented (OO/classes), and functional (FP).

> JS is a compiled language, meaning the tools (including the JS engine) process and verify a program (reporting any errors!) before it executes.