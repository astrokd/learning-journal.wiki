# Express Routing & Connected API
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-08/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-08/DISCUSSION.md)

**Manage Routes in separate modules**
- index.js - Entry Point
- server.js - Hub, Exported Server
- models/categories.js - Data Models
- routes/categories.js - Routers and Handlers

### [using express routing](https://expressjs.com/en/guide/routing.html)

> Routing refers to how app endpoint respond to client requests.

Basic server with route:
```javascript
var express = require('express')
var app = express()

app.get('/', function(req, res) {
  res.send('hello world')
})
```

Different route methods like `app.get`, `app.post`, ...

example route paths based on string.

route path to /about
```javascript
app.get('/about', function (req, res) {
  res.send('about')
})
```

route path will match anything with an “a” in it.
```javascript
app.get(/a/, function (req, res) {
  res.send('/a/')
})
```

```
Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }
```


```javascript
app.get('/users/:userId/books/:bookId', function (req, res) {
  res.send(req.params)
})
```

### [express routing](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)