Welcome to the AES-I wiki!

## Communication Protocol Development

In this part of the project our main goal was to implement ways of using SmartData as our communication protocol. In the following sessions we will describe what we were able to achieve, limitations, and next steps.

### SmartData on Linux - Experiments

Based on our colegue's code, We were able to start exploring how we can employ SmartData on our project. We started our implementation by exploring how SmartData works. The executed steps were the following:
1. Execute the code with an initial version of SmartData on Linux: Even though the latest version provided by other group seems to work, we faced some compiling errors regarding to htonl. To compile the application we added the ifdef instruction regarding to htons.


2. Spawn nodes and sink: in this step we started udp server on Linux on port 5001. After running this server, we were able to spawn one node and one sink. The following image presents an execution of two nodes:

[https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/nodes.jpeg](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/nodes.jpeg)

