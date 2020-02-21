# API Server
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-09/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-09/DISCUSSION.md)


### Express: Router Parameters
- Parameters on routes
  - `app.get('/places/:city', (req,res) => {...`
- middleware on a route
  - `app.get('/places/:city', getZip, (req,res) => {...`
- middleware on every request
  - `app.use(getZip)`

A function can be called when only a route with a city param is called.
```javascript
router.param('city', function (req, res, next, id) {
  console.log('Only runs on routes that have a city param')
  next()
})
```
Will run here.
```javascript
router.get('/places/:city', function (req, res, next) {
  res.send(`Zip: ${req.body.zip}`);
})
```
### Sub Documents in Mongoose

Mongoose helps provide structure to a NoSQL database.  Mongoose has "Sub Documents" that allow you to create a list of documents within a document.  

Sub Documents are good for supportive data, and allows you to bring in data from other documents with out keeping them connected.

### Joining Data/Documents in Mongo

There are times when data from two different Mongo documents need to be connected realtime, joining noSQL DB isn't really done.

#### Direct Population (References)
Quicker find but save update and delete require extra management.

### Virtual Joins
Slow but convenient
