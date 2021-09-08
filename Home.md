Welcome to the AES-I wiki!

## Communication Protocol Development

In this part of the project, our main goal was to implement ways of using SmartData as our communication protocol. In the following sessions, we will describe what we were able to achieve, limitations, and next steps.

### SmartData notes

### SmartData on Linux

Based on our colleague's code, We were able to start exploring how we can employ SmartData on our project. We started our implementation by exploring how SmartData works. The executed steps were the following:
1. Execute the code with an initial version of SmartData on Linux: Even though the latest version provided by the other group seems to work, we faced some compiling errors regarding htonl. To compile the application we added the ifdef instruction regarding htons.

2. Start a UDP Server on port 5001: To achieve this task we used nc with the following command:  nc -u -l 5001 -v

3. To test interact with our server we also used netcat with the following command: nc -u localhost 5001 -v

4. Spawn nodes and sink: After running the UDP server, we were able to spawn nodes and one sink. The following image presents an execution of two nodes:

![two nodes example](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/nodes.jpeg)

#### Experiments

During our experiments, we noticed that the sink wasn't working as expected, even though it seems like the sink was defined in the correct region and unit. In this part of the experiment, we tried using Wireshark, filtering port 5001. When executing the node and the sink, we noticed the following error:

![ICMP error](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/icmp.png)  


After some debugging, we found out that the UDPNIC class wasn't working as expected. So we started exploring how we can fix the send and receive function. In the next section we detailed how we alter this two function.

#### Creating UDP sockets

We start our tests by creating a simple multicast group in the 224.0.0.1 address and port 5001. The udp multicast server can be found in the file named **mc_server.py**. The main goal of this server is to receive connections from differents nodes and sink, and route the messages to others that are connected to the group. We used netcat to test whether the multicast server works as expected. The following image shows the server receiving and sending messages properly:

![multicast server](https://github.com/rodrigopmello/AES-I-Project/blob/dev/images/mc_server.png)



### UDPNIC

In this part of the experiment we started by changing the way the SmartData binds with a socket. In previous versions, each time a node or sink was about to send a message, it would bind to a new socket and port. We changed this behaviour by adding the server address configuration as a class attribute, which enabled us to define that an object from the UDPNIC class only binds to a socket in its creation. 

As we progress in our experiments, we noticed that the receiving and sending functions must be changed too. In the previous version, the function **receive_thread** spawned during an object creation, never actually executes the virtual function **receive**, that process the received packet. Our changes consist in removing the condition that used the select function, and employ the function recvfrom with the flag WAITALL. In the sending part, we changed the data sent to other peers, since since it seemed to be incorrect. We start sending the frame, not the link.

Since both the sending and receiving wasn't working as expected, the node and the sink couldn't actually process the received packets, in which the interpretation of the received packets always seemed to be a REVOKE message. We also noticed that the way that the received buffer wasn't being created correctly.
