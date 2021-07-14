# Findings

In this section, We're going to present relevant remarks about our findings for the Autonomous Embedded Systems I course - project and labs

## Lab I: Tools for the Project - CARLA Simulator

Since CARLA seems to be one of the most well-established simulator, we decided to start exploring its resources and documentation. Following this strategy, we find out that: 
1. CARLA has tons of contents and documentation, which can help us to understand how things work.
2. Many relevant papers use CARLA, stressing our collegues claim that it is one of the most well-established simulator.


## Lab II: Simple Simulation with Adjacent Tools

In this lab, we installed the CARLA simulator on Linux. The following steps were executed:


1. Install and run CARLA_0.8.2: in this step, we were able to run CARLA without major problems, however, we noticed that the PythonAPI wasn't available. Since executing a simple script was the main goal in this lab, we decided to install a newer version.
2. Install and run CARLA_0.9.10: in this version, PythonAPI examples files were provided, which enable us to spawn news cars and pedestrians. During the execution, some errors occurred. However, these errors were related to collusions, and in the end, some cars and pedestrians were successfully spawned. Here's an example of CARLA running:

![](https://github.com/rodrigopmello/AES-I-Labs/blob/main/images/carla-simulator-example.png?raw=true)
