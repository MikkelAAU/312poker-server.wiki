Welcome to the 312poker-server wiki!

This program is built with a TCP (sockets) communication protocol. The client opens a longer-lived channel between it and the server, where both can send each other anything (data) anytime. Any one can terminate at any time. 

The server is running and a client initially creates a new connection socket with the server, tells it that it is socket #??? that wants to connect, the server accepts and the socket can now create a username and act in the lobby of the game. The connection stays open, when some one at that time sends a new message, the server checks for all clients and sends the message to all of them except for the sender. 

When the clients all entered the command 'ready' a new thread HandleASession is created wherein the game will take place.

-----------------------------------------------------------------------------------------------------------------------
