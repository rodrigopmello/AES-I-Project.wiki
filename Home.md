Welcome to the AES-I wiki!

## Communication Protocol Development

In this part of the project our main goal was to implement ways of using SmartData as our communication protocol. In the following sessions we will describe what we were able to achieve, limitations, and next steps.

### SmartData on Linux - Experiments

Based on our colegue's code, We were able to start exploring how we can employ SmartData on our project. We started our implementation by exploring how SmartData works. The executed steps were the following:
1. Execute the code with an initial version of SmartData on Linux: Even though the latest version provided by other group seems to work, we faced some compiling errors regarding to htonl. To compile the application we added the ifdef instruction regarding to htons.

2. Start an UDP Sever on port 5001: To achieve this task we used nc with the following command: nc -u localhost 5001 -v

3. Spawn nodes and sink: In this step we started udp server on Linux on port 5001 using . After running the UDP server, we were able to spawn nodes and one sink. The following image presents an execution of two nodes:

![two nodes example](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/nodes.jpeg)


