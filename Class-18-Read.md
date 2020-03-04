# Socket.io
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-18/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-18/DISCUSSION.md)

### Web Sockets
A communication protocol that provides bidirectional comms between a client and a server over TCP to allow for real time data transfer

### Socket.io
Is a library that enables real-time full duplex communication between client and web server.  Client side there is a library that runs inside the browser, and server side a library for node.js

### Connections
- With TCP you connect to directly to server
- With Socket.io you connect over HTTP and kept open with the WebSocket Protocol.

### Messaging
- Node events are sent with `emit()` and received with `on()`, Socket.io uses the same...
- event driven node apps can emit and hear events but only within the app.
- With Socket.io, disconnected participants can connect.
  - Client app connects to a running Socket.io server
  - Client app emits speak event to server with data
  - Server decides what to do with the event
  - Other clients connected to server can hear the event
  - **Not every client will have a listener for every event**
  - **The server may not have a listener for every event a client sends**

Additional Resources


- [https://www.tutorialspoint.com/socket.io/](https://www.tutorialspoint.com/socket.io/)
- [https://www.educba.com/websocket-vs-socket-io/](https://www.educba.com/websocket-vs-socket-io/)
- [https://socket.io/docs/server-api](https://socket.io/docs/server-api)
- [https://socket.io/docs/client-api](https://socket.io/docs/client-api)
- [Socket Testing Tool](https://amritb.github.io/socketio-client-tool/)
