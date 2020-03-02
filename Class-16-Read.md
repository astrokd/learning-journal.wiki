# Event Driven Applications
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-16/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-16/DISCUSSION.md)

Event Driven Programming is software that respond to events.  Either after something finishes or because something happened

### Emitting Events
Something was done
```javascript
let SQL = "DELETE FROM sometable WHERE id = $1"
let values = [request.query.id];
client.query(SQL, values)
  .then( results => {
    emit('delete', request.query.id);
    res.send('Record Deleted')
  });
```


- [event-driven-programming](https://alligator.io/nodejs/event-driven-programming/)
- [nodejs.org docs: events](https://nodejs.org/api/events.html)