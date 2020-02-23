# Authentication
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-11/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-11/DISCUSSION.md)

## User Modeling

Storing user data in in a database should be protected from anything getting access to sensitive information, passwords should be encrypted using a hashing algorithm, models that have sensitive data should be never be sent to client apps, instead a second secured model with strictly limited access should be.

## Cryptography

Cryptography is the science of encoding messages.

[GNU Collaborative International Dictionary of English](http://gcide.gnu.org.ua/)

## Hash Algorithms

When identical data is passed into a Hash Algorithm the same hash will always be produced.  Passwords are authenticated by comparing a hash of the password sent with the hash stored in the user model.

## Cypher Algorithms

Cypher Algorithms encrypt and de-encrypt data using a key only the server knows.

## Basic Authorization

Basic Authorization is a common method to send username and password in an http request.
In Browsers
```javascript
let encoded = window.btoa('someusername:P@55w0rD!')
// c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==

let decoded = window.atob('c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==');
// someusername:P@55w0rD!
```
In Node
```javascript
let base64 = require('base-64');

let string = 'someusername:P@55w0rD!';
let encoded = base64.encode(string); // c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==
let decoded = base64.decode(encoded); // someusername:P@55w0rD!
```

### Bookmark / Skim
- [basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication)
- [intro to jwt](https://jwt.io/introduction/) | JSON Web Token
- [OWASP auth cheatsheet](https://owasp.org/www-project-cheat-sheets/cheatsheets/Authentication_Cheat_Sheet.html)
- [bcrypt docs](https://www.npmjs.com/package/bcrypt) | npm package
