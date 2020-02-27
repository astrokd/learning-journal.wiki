# Bearer Authorization
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-13/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-13/DISCUSSION.md)

Following Basic Authentication or OAuth and signin was successful, a secondaru authentication can be used, called **Bearer Token**.  These tokens are encoded JSON objects that contain (bear) info that a client was previously authenticated by BasicAuth or OAuth.

Bearer Tokens are sent after initial signin and must be sent everytime a request is made.

In express applications this is done in middleware and the user model.
```javascript
app.get('/somethingsecret', bearerToken, (req,res) => {
  res.status(200).send('secret sauce');
});

function bearerToken( req, res, next ) {
  let token = req.headers.authorization.split(' ').pop();
  try {
    if ( tokenIsValid(token) ) { next(); }
  }
  catch(e) { next("Invalid Token") }
}

function tokenIsValid(token) {
  let parsedToken = jwt.verify(token, SECRETKEY);
  return Users.find(parsedToken.id);
}
```
> from [jwt.io/introduction/](https://jwt.io/introduction/)

JSON Web Tokens (JWT) are an open standard for securely sending information.  JWTs are digitally signed so the generator can be trusted and the wasn't modified during transport.

JWT can be used for Authorization and Information Exchange.


-[Video: JWTs Explained](https://www.youtube.com/watch?v=926mknSW9Lo)
JWT is Compact, fast and self contained,

Structure: `<aaaaHEADERaaaa>.<bbbbPayloadbbbb>.<ccccSignatureccccc>`

