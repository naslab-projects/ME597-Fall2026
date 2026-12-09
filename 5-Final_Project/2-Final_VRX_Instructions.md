# ME 597- Final Project

## Final Project using VRX (Virtual Robot X)

### Introduction
The objective of the final project is to put into practice different concepts that have been acquired during the lab activites using the simulation environment and ROS2. This is an **individual** project.

This version of the final project will be done using the Virtual RobotX (VRX) Simulator linked [here](https://github.com/osrf/vrx). This is a marine robotics simulation environment used to simulate tasks with an autonomous boat (WAM-V) as part of the RobotX competition. The environment is heavily documented [here](https://github.com/osrf/vrx/wiki). While developing, please make sure that you are looking at the most recent wiki page and *not* the VRX Classic pages, which are for the ROS1 version of the simulator.

Note that throughout this document, and the VRX documentation, the vehicle is referred to interchangeably as a USV (unmanned surface vehicle, broad term to describe a class of robots, like "ground vehicle") and WAM-V (brand-specific vehicle, like "Turtlebot").

### Setup
You will need to follow the tutorial linked [here](https://github.com/osrf/vrx/wiki/getting_started_tutorial) to install the VRX software. These steps are summarized below:.

1) Follow the instructions [here](https://github.com/osrf/vrx/wiki/preparing_system_tutorial) if installing on a host computer or [here](https://github.com/osrf/vrx/wiki/docker_install_tutorial) if you will run VRX inside a Docker container. 
    * Note: we recommend running VRX inside a Docker container, as it is faster to set up.
2) Install VRX as shown [here](https://github.com/osrf/vrx/wiki/installation_tutorial). 
3) Test the installation using [this](https://github.com/osrf/vrx/wiki/running_vrx_tutorial) brief tutorial.
4) Read the documentation provided [here](https://github.com/osrf/vrx/wiki/getting_around_tutorial), with a focus on [how to drive the WAM-V](https://github.com/osrf/vrx/wiki/teleop_tutorial) and [articulate the thrusters](https://github.com/osrf/vrx/wiki/thruster_articulation_tutorial). We request that you use the [default WAM-V configuration](https://github.com/osrf/vrx/wiki/default_wamv_tutorial), but the customization documentation may be of interest for other projects.

### Assignment
Four tasks from the VRX 2023 competition are selected as tasks for the final project. You can find information for these tasks in the [task_tutorials](https://github.com/osrf/vrx/wiki/vrx_2023-task_tutorials#individual-tasks) section of the wiki. The tasks are as summarized below and generally increase in diffculty as the task number increases:


1) [Wayfinding](https://github.com/osrf/vrx/wiki/vrx_2023-wayfinding_task): Navigate through a series of published waypoints (position and orientation).
2) [Perception](https://github.com/osrf/vrx/wiki/vrx_2023-perception_task): Identify a series of markers using perceptive sensors and report their locations.
3) [Wildlife Encounter and Avoid](https://github.com/osrf/vrx/wiki/vrx_2023-wildlife_task): Track a heterogeneous set of moving animals representing animal life and plan an appropriate action according to the animal type. 
4) [Follow the Path](https://github.com/osrf/vrx/wiki/vrx_2023-follow_the_path_task): Traverse a channel marked by pairs of colored buoys, while avoiding obstacles.
 
More details regarding the tasks and scoring are available in the official [VRX task descriptions document](https://robonation.org/app/uploads/sites/2/2023/05/VRX2023_Task-Descriptions_v1.1.pdf) Technical details regarding the tasks is available in the [technical guide](https://robonation.org/app/uploads/sites/2/2023/07/VRX2023_Technical-Guide_v1.2.pdf). You can ignore instructions about how to submit code for competition, and the tasks that are not part of the final project.

### Grading

Points will be based on the scoring described in the [VRX task descriptions document](https://robonation.org/app/uploads/sites/2/2023/05/VRX2023_Task-Descriptions_v1.1.pdf), scaled to the available points of the task in the table below:

| Task |        | Available Points |
| :--: | -------| :--------------: |
|  1   |        |       30         |
|  2   |        |       30         |
|  3   |        |       40         |
|  4   |        |       40         |

### Guidelines
* You should follow the same submission conventions as in prior labs.
* For each of the tasks you are implementing, create a new package with the following conventions:
    * Named `task_N`, where N is the task number you are implementing, and containing solution node `task_N.py`
    * Launch file named `task_N_launch.py`, again replacing N with the task number you are implementing (this can be run separately from the world launch file)
    * Solution can be launched with `ros2 launch task_N task_N_launch.py`
* While the instructions for each task note that you can manually drive the WAM-V to complete the task, for this project, the tasks should be completed *AUTONOMOUSLY*. You may use manual control in testing and exploring the simulation environment.
* Your solutions will be evaluated in part based on the scores available through the VRX scoring plugins. This may include testing in other worlds other than the default.
* Please use the default vehicle configuration (H-thruster configuration). 

### Presentation
Finally, you will give a 5-7 slide presentation. This must contain a concise explanation of the algorithms employed to solve each of the tasks. In case you have not completed some of the tasks that you selected to reach 90 points, the slides should explain what you tried, and your explanations for why a particular task is not working. You have a maximum of 10 minutes for the presentation.

Additonally, there will be 5 minutes of Q&A. Technical questions will be asked based on what you have achieved and demonstrated. If you finished some tasks or functions but failed to answer the related technical questions, you will receive zero for the final project.

### Rubric
* 30 pts: Task 1
* 20 pts: Task 2
* 40 pts: Task 3 or 4
* 20 pts: 5-7 Presentation Slides
* (Up to -20 pts): Negative points - Missed final project presentation.
* **Free +10 pts** for attempting VRX



