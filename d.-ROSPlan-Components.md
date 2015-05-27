ROSPlan Components 
=================
 
ROSPlan includes several generic components that serve as buffer platforms between ROSPlan nodes (Knowledge Base and Planning System) and ROS controllers. By default, ROSPlan includes 2 interfaces: **rosplan_interface_mapping**, and **rosplan_interface_movebase**, which serves for different functionalities of ROSPlan. These interfaces can be altered for different project implementations.  
 
#### Rosplan_Interface_Movebase
 
The function of this package is to convert a PDDL “goto_waypoint” action into a goal for the MoveBase ROS controller. _RPMoveBase_ class connects ROSPlan nodes to existing ROS Movebase library. In PDDL domain file, visiting waypoints action is called “_goto_waypoint_”. This class listens to `/kcl_rosplan/action_dispatch` topic (_rosplan_dispatch_msgs::ActionDispatch_) for this PDDL action and dispatches _move_base_msgs::MoveBaseGoal_  action. Pose data are fetched from scene database (implemented by _MongoDB_) in order to perform MoveBase ROS action.  
 
See _RPMoveBase_ class definition and implementation in `/rosplan_interface_movebase/include/` and `/rosplan_interface_movebase/src` directories. 
 
#### Rosplan_Interface_Mapping 
 
This package generates waypoints using a **Probabilistic Road Map (PRM)** and are stored in the Knowledge Base. Before waypoints are generated, existing roadmaps are cleaned from Knowledge Base and SceneDB. Then, a new roadmap is generated with randomised coordinates (this part of the code can be changed for non-random waypoint generation), and generated “waypoint” objects are added to Knowledge Base by `/kcl_rosplan/update_knowledge_base` ROS service. In addition to waypoints generated, PDDL predicates (i.e. _(connected ?from ?to)_)  and functions (i.e. _(distance ?wp1 ?wp2)_) are required to be stored in Knowledge Base to construct a complete roadmap. You need to make changes in _RPRoadmapServer.cpp_ for a different PDDL domain.  
 
See RPRoadmapServer class definition and implementation in `/rosplan_interface_mapping/include/` and `/rosplan_interface_mapping/src/` directories.

#### ROSPlan_interface_Turtlebot2
 
This package makes the robot to rotate around quickly so that the laser scans (white lines created in Rviz when robot is facing an obstacle) can be matched to the map in order to localise the vehicle. Instead of manually giving a 2D pose estimate of the robot in RViz, this component will be able to "_localise_" the robot in current map; so that pose of robot in _/base_link_ will match actual location in  _/map_.  
 
This component is not included in ROSPlan by default, in order to illustrate how a new component can be added to ROSPlan. If you want to use this feature, and learn about customized components, please visit  [ROSPlan_interface_Turtlebot2](https://github.com/KCL-Planning/ROSPlan_interface_Turtlebot2) directory.