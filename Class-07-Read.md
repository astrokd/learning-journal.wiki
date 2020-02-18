# Express
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-07/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-07/DISCUSSION.md)

### Express Routing

* For example: `app.get('/thing', (req,res) => {})`
  - when get event happens on /thing run this
  - Request `(req,...`
  - Response `...,res)`

### Express Middleware

* Deals with requests handling
  - Insures that Application and Route config'd correct before request is made.

Modularization & Separation of Concerns

#### CRUD Operations with REST and Express
- CREATE
  - app.post('/resource')
- READ
  - app.get('/resource')
- UPDATE
  - app.put('/resource/:id')
- DESTROY
  - app.get('/resource/:id')

### Server Testing
- Use supertest
  - This will hit your routes as though your server was running
  - less to go wrong
- wrap superagent in a module and setup a mock 

### Test Pyramid



#### Additional Resources
##### Videos
  - [express middleware explained](https://www.youtube.com/watch?v=9HOem0amlyg)
##### Bookmark / Skim
  - [using express middleware](https://expressjs.com/en/guide/using-middleware.html)
  - [express middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)
  - [using express routing](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)
  - [supertest](https://github.com/visionmedia/supertest)
  - [express middleware list](https://expressjs.com/en/resources/middleware.html)
  - [http status codes](https://www.restapitutorial.com/httpstatuscodes.html)