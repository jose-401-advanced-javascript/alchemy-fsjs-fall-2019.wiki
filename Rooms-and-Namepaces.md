**Namespaces**
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

The deafault namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.This namespace is identified by io.sockets or simply io.

To set up a custom namespace, you can call the of function on the server-side, on the client side, you tell Socket.IO client to connect to that namespace.

**Room**
Within each namespace, you can also define arbitrary channels that sockets can join and leave. You can call join to subscribe the socket to a given channel and then simply use to or in (they are the same) when broadcasting or emitting. To leave a channel you call leave in the same fashion as join.

Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id. This makes it easy to broadcast messages to other sockets.