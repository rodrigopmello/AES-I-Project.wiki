# Findings

In this section, We're going to present relevant remarks about our findings for the Autonomous Embedded Systems I course - project and labs

## Lab I: Tools for the Project - CARLA Simulator

Since CARLA seems to be one of the most well-established simulators, we decided to start exploring its resources and documentation. Following this strategy, we find out that: 
1. CARLA has tons of content and documentation, which can help us to understand how things work.
2. Many relevant papers use CARLA, stressing our colleagues claim that it is one of the most well-established simulators.


## Lab II: Simple Simulation with Adjacent Tools

In this lab, we installed the CARLA simulator on Linux. The following steps were executed:

1. Install and run CARLA_0.8.2: in this step, we were able to run CARLA without major problems, however, we noticed that the PythonAPI wasn't available. Since executing a simple script was the main goal in this lab, we decided to install a newer version.
2. Install and run CARLA_0.9.10: in this version, PythonAPI examples files were provided, which enable us to spawn news cars and pedestrians. During the execution, some errors occurred. However, these errors were related to collusions, and in the end, some cars and pedestrians were successfully spawned. Here's an example of CARLA running:

![](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/carla-simulator-example.png?raw=true)




## Lab III: AV Model

Carla provides some sensors and cameras implementation. If someone wants to add a new sensors, it is required to change libCarla. We will present some notes regard about that topic later. Here's the list of the sensors and cameras:
 
* sensor.camera.rgb
* sensor.camera.depth
* sensor.camera.semantic_segmentation
* sensor.lidar.ray_cast
* sensor.other.collision
* sensor.other.lane_detector
* sensor.other.obstacle

We're gonna briefly present some description about each sensor and camera and the data produced/consumed by them. One can access the official documents, however, we're doing this for educational and studies purposes.


### [Creating new sensors](https://carla.readthedocs.io/en/latest/tuto_D_create_sensor/)

Requirements: 
1. Build CARLA from source: requires 130 gb (cries in SSD) - [build tutorial](https://carla.readthedocs.io/en/latest/build_linux/)
2. Remember how to code in C++.
3. Understand UE4 API.

#### Definitions and notes



## Lab IV: Communication Subsystem

In this lab, we tried to explore how CARLA communication occurs and how we can add different application communication protocol during our experiments. Our main findings are the following (some of them may not be related to this lab purpose):
1. We start by trying to run CARLA with lower graphics settings: Based on CARLA's documentation, the default settings use Vulkan and Epic graphics quality. The documentation also presents that some users have problems while running CARLA with Vulkan on Linux. Taking these notes into consideration, we tried executing CARLA with opengl and low-quality graphics. This setup enables us to execute CARLA without problems!
2. Since CARLA requires a lot of computational resources, we decided to run the PythonAPI's script on a different machine, which worked really well (We used --host to change the default host IP).
3. CARLA Communication: in this step, we start studying how to interact with CARLA. The protocol used during client and server interaction is TCP. The following image shows CARLA's communication pipeline:
![](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/pipeline-carla.png?raw=true) 
3.1. One of the strategies could be changing libCarla and add our application communication protocol. However, it does not seem the most suitable approach.
4. CARLA Integration: During our studies, we faced a promising approach to integrate our communication protocol with CARLA. We find an interesting presentation about CARLA integrating with Autoware and ROS. 
5. The ROS bridge enables two-way communication between ROS and CARLA. The information from the CARLA server is translated to ROS topics. In the same way, the messages sent between nodes in ROS get translated to commands to be applied in CARLA.
6.The following images present an overview of this integration:

![](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/ros-pipeline.png?raw=true)
![](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/ros-design.png?raw=true)


### Next steps and questions

1. Explore how this integration works and how it can help us to integrate our communication protocol.
2. How can we use ROS communication;
2.1. Which kind of communication protocol will we use? Topics, Services, Actions...
2.2. Install ROS bridge

## Notes

[ROS communication](http://wiki.ros.org/ROS/Patterns/Communication)

[Integration video](https://www.youtube.com/watch?v=ChIgcC2scwU&ab_channel=CARLASimulator)

[ROS introduction](http://wiki.ros.org/ROS/Introduction)

[ROS message](http://wiki.ros.org/Messages)