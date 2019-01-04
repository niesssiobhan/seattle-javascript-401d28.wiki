# Socket.io Namespaces and Rooms
* Namespaces: means assigning different endpoints or paths
* namespacing your sockets allows you to minimize the number of resources
* default namespace: you call the default namespace / and it’s the one Socket.IO clients connect to by default and the server listens to by default
* namespace: identified by _io.sockets_ or simply _io_
*  namespace emits a _connection_ event that receives each _Socket_ instance as a parameter
* set up a custom namespace you can call the _of_ function on the server-side
* client side tell _Socket.IO_ client to connect to that namespace
* Rooms: define arbitrary channels that sockets can _join_ and _leave_
* join: called to subscribe the socket to a given channel
* use _to_ or _in_ when broadcasting or emitting
* default room:  identified by a random _Socket#id_
* disconnection: sockets _leave_ all the channels they were part of 
* outside the context of your Socket.IO processes: _socket.io-redis_ and_ socket.io-emitter_