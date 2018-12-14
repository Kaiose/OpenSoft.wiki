 We have implemented a game server with open source using the Epoll server.
The Epoll server provided TimeOut functionality and packet processing. 
We made the packet processing more efficient using a thread.
We also create a Session to parse the received packet and store it in the queue, 
add the contents to send the packet to the client from the queue, 
and the Packet class to perform different things according to the packet.

 We made the game using Unity. 
this is also open source.
We have added an asynchronous socket handling method to the game source.
In addition, we added the task of sending and receiving packets by connecting to a server made with Linux.

![](https://github.com/Kaiose/OpenSoft/blob/master/ClassDiagram.png)
it would be little different(it was made early day and we have chaged a structure of this project)

![](https://github.com/Kaiose/OpenSoft/blob/master/exampleModel.PNG)
This is a picture we are demonstrating!!!!

[Video Clip](http://kaiose30.tistory.com/85)


