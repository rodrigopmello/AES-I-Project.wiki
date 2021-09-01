Welcome to the AES-I wiki!

## Communication Protocol Development

In this part of the project, our main goal was to implement ways of using SmartData as our communication protocol. In the following sessions, we will describe what we were able to achieve, limitations, and next steps.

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


We believe that the error can stop the sink from receiving updates from the node.