### Installation

Get the prerequisites:

_(for Indigo)_
`sudo apt-get install flex ros-indigo-mongodb-store ros-indigo-tf2-bullet freeglut3-dev`

_(for Hydro)_
`sudo apt-get install flex ros-hydro-mongodb-store ros-hydro-tf2-bullet freeglut3-dev`

Select a catkin workspace or create a new one:

```sh
mkdir -p ROSPlan/src
cd ROSPlan/src
```

Get the code:
```sh
git clone https://github.com/clearpathrobotics/occupancy_grid_utils
git clone https://github.com/KCL-Planning/rosplan
# optionally get the turtlebot interfaces
git clone https://github.com/KCL-Planning/rosplan_interface_turtlebot2
```

Compile everything:
```sh
source /opt/ros/hydro/setup.bash
catkin_make
```