We have implemented a game server with open source using the Epoll server.
The Epoll server provided TimeOut functionality and packet processing. 
We made the packet processing more efficient using a thread.
We also create a Session to parse the received packet and store it in the queue, 
add the contents to send the packet to the client from the queue, 
and the Packet class to handle different things according to the packet.