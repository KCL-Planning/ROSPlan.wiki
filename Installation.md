### Installation
Get the prerequisites:
```sh
sudo apt-get install ros-hydro
sudo apt-get install ros-hydro-mongodb-store
```
Select a catkin workspace or create a new one:
```sh
mkdir -p ROSPlan/src
cd ROSPlan/
```
Get the code:
```sh
git clone https://github.com/KCL-Planning/ROSPlan.git src/
```
Compile everything:
```sh
source /opt/ros/hydro/setup.bash
catkin_make -j1
```
Finally you can source the ROSPlan workspace:
```sh
source devel/setup.bash
```