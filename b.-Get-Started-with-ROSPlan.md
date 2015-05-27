### Running a Demo with the Turtlebot 

The turtlebot demo is a simple exploration mission. The turtlebot will visit randomly generated waypoints around a map. 
The domain for this demo is in the `rosplan_planning_system` package, as `common/domain.pddl`.
 
To run the demo first follow the installation instructions and quick-start guide for Turtlebot simulation and Gazebo:

[Turtlebot Gazebo](http://wiki.ros.org/turtlebot_gazebo) 

[Turtlebot Simulator](http://wiki.ros.org/turtlebot_simulator) 


Then source the ROSPlan workspace: 
```sh 
source /devel/setup.bash 
catkin_make 
```
Ubuntu has a MongoDB service running in the background from the boot. You need to stop this service before you run the simulation: 

`sudo service mongodb stop `

Now, you can launch Turtlebot and script: 
```sh 
roslaunch rosplan_demos turtlebot.launch 
sh src/rosplan_demos/scripts/turtlebot_explore.bash 
```
turtlebot.launch will start the turtlebot simulation, Rviz, and ROSPlan. 
If you are using Indigo, you will get the following error: 

```sh 
while processing /opt/ros/indigo/share/turtlebot_gazebo/launch/turtlebot_playground.launch: 
Invalid roslaunch XML syntax: [Errno 2] No such file or directory:
u'/opt/ros/indigo/share/turtlebot_gazebo/launch/turtlebot_playground.launch' 
The traceback for the exception was written to the log file
```

This error results from file name difference in different UBUNTU versions. In this case, you need to change launch file name: `turtlebot_playground.launch` to `turtlebot_world.launch` in `/rosplan_demos/launch/turtlebot.launch` file. 
 
turtlebot_explore.bash calls a ROSPlan component service to generate a roadmap (you can see in rviz); adds exploration goals; and then calls the planning system service. Before running .bash file, observe the location of the robot in Gazebo environment, and manually localise the robot in Rviz environment. (using 2D Pose Estimation in Rviz).

The turtlebot will move around the waypoints, exploring the environment. More components can be designed and added to this demo in order to increase capability of ROSPlan.

You should see output from the planning system, something like: 

```sh 
... 
KCL: (PS) Dispatching plan 
KCL: (PS) Dispatching action [0, goto_waypoint, 10.024417, 10.000000] 
KCL: (MoveBase) action recieved 
KCL: (PS) Feedback received [0,action enabled] 
KCL: (MoveBase) action finished: SUCCEEDED 
KCL: (PS) Feedback received [0,action achieved] 
... 
```

![rospls](http://cdn.makeagif.com/media/5-26-2015/VCqmqw.gif)

Planning System (PS) generates a problem file in `rosplan_planning_system/common/problem.pddl`, finds a valid plan using POPF and stores it in `rosplan_planning_system/common/plan.pddl` file. The generated plan of this example will look like this:
```sh 
10.001: (goto_waypoint kenny wp0 wp0)  [10.000] 
20.002: (goto_waypoint kenny wp0 wp1)  [10.000] 
30.003: (goto_waypoint kenny wp1 wp2)  [10.000] 
40.004: (goto_waypoint kenny wp2 wp3)  [10.000] 
50.005: (goto_waypoint kenny wp3 wp4)  [10.000] 
60.006: (goto_waypoint kenny wp4 wp5)  [10.000] 
```
***