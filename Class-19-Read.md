# Message Queues
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-19/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-19/DISCUSSION.md)

### Message Queues
The Queue Server routes events and messages between clients.

#### What is a message
- `queue` - which bucket does this event belong to?
- `event` - what event has happened
- `payload` - data associated with event

### Real Time vs Queued Messaging
- Real Time sends messages as they are received, some messages might not be received if the client or server has a connection issue
- Queue tracks delivery of messages and any broadcast that is not delivered remains in the queue until it is.

- [socket.io/docs/rooms-and-namespaces/](https://socket.io/docs/rooms-and-namespaces/)
- [socket.io emit-cheatsheet](https://socket.io/docs/emit-cheatsheet/)