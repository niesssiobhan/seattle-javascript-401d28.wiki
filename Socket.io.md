# Socket.io
* Sockets: have been the solution around most real-time chat systems are architected. Providing a bi-directional communication channel between a client and a server
* Setting up the framework: set up a HTML webpage that is able to serve out a form and a list of messages
* Set up with Node.js framework express to end the process 
* npm install-save is used to populate the dependencies that are needed
* Express is going to create and initialize app to be a function handler 
* Define a route handler / that is then called when your home website has been hit
* Create server listener that is on port 3000
* You will create a index.html file that will you will be serving
* Refactor your route handler so that you are able to use sendFile
* Integrating Socket.io: this is composed of two parts, 1- a server that integrates with the Node.js HTTP server:socket.io and then 2- a client library that loads on the browser side: socket.io-client
* During the development socket.io serves the client automatically 
* Emitting events: the main idea behind socket.io is that you are able to send and also receive any event that you want and with data you want 
* In order to send and event to everyone socket.io has to give you the io.emit
* Socket.IO enables real-time bidirectional event-based communication
* Socket.IO is built on top of the WebSockets API (Client side) and Node.js


