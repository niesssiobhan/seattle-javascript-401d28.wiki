# Socket.io with React
* WebSocket is basically an internet communication protocol with a relevant interesting feature: it provides a full-duplex channel over a single TCP connection
* WebSockets, a client and a server will be able to talk to each other in real time
* once connected, a client will be able to receive data from the server, without any need to continuously refresh the web page
* the server will also be able to receive data in real time from the client inside the same connection
* WebSockets ability to work with an event-driven model: both the server and the client can react to events and messages
* you can listen for a connection event, fire up a function when a new user connects to the server, emit a message
* Socket.IO is not an WebSocket implementation
* The on() method takes two arguments: the name of the event, in this case “connection” and a callback which will be executed after every connection event
* The connection event returns a socket object which will be passed to the callback function
* The client can listen for the event with the on() method and do something with the data contained inside the message/event


