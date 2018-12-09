# Overview

Socket.IO P2P establishes a bidirectional events channel between two peers with a server fallback by setting up a WebRTC connection between peers and communicates using the socket.io-protocol.

Socket.IO is used to transport signaling data and as a fallback for clients where the WebRTC PeerConnection is not supported. 

# Usage

### Server:

    var io = require('socket.io')(server);

    var p2p = require('socket.io-p2p-server').Server;

    io.use(p2p);



### Client:

    var P2P = require('socket.io-p2p');

    var io = require('socket.io-client');

    var socket = io();

    var p2p = new P2P(socket);

    p2p.on('peer-msg', function (data) {

        console.log('From a peer %s', data);

    });

Full usage can be found here: [https://github.com/socketio/socket.io-p2p](https://github.com/socketio/socket.io-p2p)

# Demo
* [Demo application](https://github.com/socketio/socket.io-p2p/tree/master/examples/chat)
* [Tutorial from official Socket.IO blog](https://socket.io/blog/socket-io-p2p/)

# Background on peer-to-peer networks
[An overview of P2P networks](http://cs.berry.edu/~nhamid/p2p/)
### Client-server model network: 
<img src="https://i.imgur.com/n45oOk0.png" width="250">

### P2P model: 
<img src="https://i.imgur.com/qBQUeM6.png" width="250">