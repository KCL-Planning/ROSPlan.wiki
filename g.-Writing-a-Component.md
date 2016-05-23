## Writing a Component

This page contains a tutorial for writing ROSPlan components.

This tutorial is written for C++, ROS Hydro/Indigo. The code used as an example is available in the `rosplan_interface_movebase` package.

##### Table of Contents

- [Component Overview](g.-Writing-a-Component#component-overview)
- [Writing an action component](g.-Writing-a-Component#writing-an-action-component)
 - [Create package](g.-Writing-a-Component#create-package)
 - [Header file](g.-Writing-a-Component#header-file)
 - [Source file](g.-Writing-a-Component#source-file)
 - [CMakeLists](g.-Writing-a-Component#cmakelists)

***
### Component Overview

Components are used to:

1. connect PDDL actions dispatched by the Planning System to ROS action servers and other types of low level control (_action component_); and
1. process sensor input and add or remove knowledge from the Knowledge Management System (_sensor component_).

A single component can handle multiple PDDL actions and process sensor output, although this might impact the reuse of the code.

***
### Writing an action component

An action component:

1. receives a PDDL action from the topic: `kcl_rosplan/action_dispatch` (see [action dispatch](f.-Planning-System#action-dispatch));
1. only responds to certain PDDL actions;
1. publishes feedback "action enabled" on the topic: `kcl_rosplan/action_feedback` (see [action feedback](f.-Planning-System#action-feedback));
1. optionally **does something**; and finally,
1. publishes feedback "action achieved" or "action failed" on the topic: `kcl_rosplan/action_feedback`.

(1), (2), (3), and (5) are all handled by the RPActionInterface.cpp class. Almost all action components can be implemented by extending this class. You can refer to the source code for this class here:<br/>
[RPActionInterface](https://github.com/KCL-Planning/ROSPlan/blob/master/rosplan_planning_system/include/rosplan_action_interface/RPActionInterface.h)

The following text will describe how to extend this class to implement (4).

As an example we are writing a component to pass the PDDL action "goto\_waypoint" to the move\_base simple action server. This code is taken from [here](https://github.com/KCL-Planning/ROSPlan/tree/master/rosplan_interface_movebase).

The example component is a node that:
* responds to a "goto\_waypoint" PDDL action from the `kcl_rosplan/action_dispatch` topic, and
* dispatches a goal to move\_base.


**Example PDDL Domain**
```Lisp
(define (domain turtlebot)

(:requirements :strips :typing :fluents :disjunctive-preconditions :durative-actions)

(:types
	waypoint 
	robot
)

(:predicates
	(robot_at ?v - robot ?wp - waypoint)
	(visited ?wp - waypoint)
)

;; Move to any waypoint using move_base, avoiding terrain
(:durative-action goto_waypoint
	:parameters (?v - robot ?from ?to - waypoint)
	:duration ( = ?duration 60)
	:condition (and
		(at start (robot_at ?v ?from)))
	:effect (and
		(at end (visited ?to))
		(at end (robot_at ?v ?to))
		(at start (not (robot_at ?v ?from))))
)
)
```

More information on the move\_base package can be found on the ROS wiki: [move_base](http://wiki.ros.org/move_base).

#### Create Package

Follow the standard ROS procedure for creating a package, the tutorial for which can be found on the ROS wiki: [Creating a ROS Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage). Create a package called "rosplan\_interface\_movebase".

When adding dependencies in package.xml and CMakeLists, add the following dependencies (as both build\_depend and run\_depend):<br/>
diagnostic\_msgs<br/>
rosplan\_dispatch\_msgs<br/>
rosplan\_knowledge\_msgs
rosplan\_planning\_system

These packages contain the PDDL action dispatch and feedback messages, and the Knowledge Management System services.

#### Header file

Create a folder for include files. From the package folder:
```
mkdir -p include/rosplan_interface_movebase/ 
```

and create a new header file: "include/rosplan\_interface\_movebase/RPMoveBase.h"

_RPMoveBase.h_:
```C++
#include <ros/ros.h>
#include <vector>
#include <iostream>
#include <fstream>
#include <boost/foreach.hpp>

#include "rosplan_action_interface/RPActionInterface.h"

#include "actionlib/client/simple_action_client.h"
#include "move_base_msgs/MoveBaseAction.h"
#include "mongodb_store/message_store.h"
#include "geometry_msgs/PoseStamped.h"
#include "std_srvs/Empty.h"

#ifndef KCL_movebase
#define KCL_movebase

/**
 * This file defines the RPMoveBase class.
 * RPMoveBase is used to connect ROSPlan to the MoveBase library.
 * PDDL "goto_waypoint" actions become "move_base_msgs::MoveBase" actions.
 * Waypoint goals are fetched by name from the SceneDB (implemented by mongoDB).
 */
namespace KCL_rosplan {

	class RPMoveBase: public RPActionInterface
	{

	private:

		mongodb_store::MessageStoreProxy message_store;
		actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> action_client;
		ros::ServiceClient clear_costmaps_client;

	public:

		/* constructor */
		RPMoveBase(ros::NodeHandle &nh, std::string &actionserver);

		/* listen to and process action_dispatch topic */
		bool concreteCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg);
	};
}
#endif
```

The code is described in detail below.


The top of the file includes:
```C++
#include <ros/ros.h>
...
#include "rosplan_action_interface/RPActionInterface.h"

#include "actionlib/client/simple_action_client.h"
#include "move_base_msgs/MoveBaseAction.h"
#include "mongodb_store/message_store.h"
#include "geometry_msgs/PoseStamped.h"
#include "std_srvs/Empty.h"
```
1. the RPActionInterface class header file, which this class will extend;
2. the move\_base action message and pose message; and
3. libraries for querying mongoDB;

The declared class contains:
```C++
		mongodb_store::MessageStoreProxy message_store;
		actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> action_client;
		ros::ServiceClient clear_costmaps_client;
```
1. a message store object for accessing MongoDB;
2. the move\_base action client object;
3. a service client to clear costmaps (see [map\_server](http://wiki.ros.org/map_server)).

It also contains:
```C++
		/* constructor */
		RPMoveBase(ros::NodeHandle &nh, std::string &actionserver);

		/* listen to and process action_dispatch topic */
		bool concreteCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg);
```
The class constructor and concrete dispatch callback method. The callback method will be called from the super class when the PDDL action has been dispatched. It should implement the action.

In our example it will handle executing "goto\_waypoint" actions.

#### Source file

Create a folder for source files. From the package folder:
```
mkdir src/ 
```
and create a new source file: "src/RPMoveBase.cpp"

_RPMoveBase.cpp_:
```C++
#include "rosplan_interface_movebase/RPMoveBase.h"

/* The implementation of RPMoveBase.h */
namespace KCL_rosplan {

	/* constructor */
	RPMoveBase::RPMoveBase(ros::NodeHandle &nh, std::string &actionserver)
	 : message_store(nh), action_client(actionserver, true) {

		// costmap client
		clear_costmaps_client = nh.serviceClient<std_srvs::Empty>("/move_base/clear_costmaps");
	}

	/* action dispatch callback */
	bool RPMoveBase::concreteCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg) {

		// get waypoint ID from action dispatch
		std::string wpID;
		bool found = false;
		for(size_t i=0; i<msg->parameters.size(); i++) {
			if(0==msg->parameters[i].key.compare("to")) {
				wpID = msg->parameters[i].value;
				found = true;
			}
		}
		if(!found) {
			ROS_INFO("KCL: (%s) aborting action dispatch; PDDL action missing required parameter ?to", params.name.c_str());
			return false;
		}
		
		// get pose from message store
		std::vector< boost::shared_ptr<geometry_msgs::PoseStamped> > results;
		if(message_store.queryNamed<geometry_msgs::PoseStamped>(wpID, results)) {
			if(results.size()<1) {
				ROS_INFO("KCL: (%s) aborting action dispatch; no matching wpID %s", params.name.c_str(), wpID.c_str());
				return false;
			}
			if(results.size()>1)
				ROS_INFO("KCL: (%s) multiple waypoints share the same wpID", params.name.c_str());

			ROS_INFO("KCL: (%s) waiting for move_base action server to start", params.name.c_str());
			action_client.waitForServer();

			// dispatch MoveBase action
			move_base_msgs::MoveBaseGoal goal;
			geometry_msgs::PoseStamped &pose = *results[0];
			goal.target_pose = pose;
			action_client.sendGoal(goal);

			bool finished_before_timeout = action_client.waitForResult();
			if (finished_before_timeout) {

				actionlib::SimpleClientGoalState state = action_client.getState();
				ROS_INFO("KCL: (%s) action finished: %s", params.name.c_str(), state.toString().c_str());

				if(state == actionlib::SimpleClientGoalState::SUCCEEDED) {

					// publish feedback (achieved)
					return true;

				} else {

					// clear costmaps
					std_srvs::Empty emptySrv;
					clear_costmaps_client.call(emptySrv);

					// publish feedback (failed)
					return false;
				}
			} else {
				// timed out (failed)
				action_client.cancelAllGoals();
				ROS_INFO("KCL: (%s) action timed out", params.name.c_str());
				return false;
			}
		} else {
			// no KMS connection (failed)
			ROS_INFO("KCL: (%s) aborting action dispatch; query to sceneDB failed", params.name.c_str());
			return false;
		}
	}
} // close namespace

	/*-------------*/
	/* Main method */
	/*-------------*/

	int main(int argc, char **argv) {

		ros::init(argc, argv, "rosplan_interface_movebase");
		ros::NodeHandle nh("~");

		std::string actionserver;
		nh.param("action_server", actionserver, std::string("/move_base"));

		// create PDDL action subscriber
		KCL_rosplan::RPMoveBase rpmb(nh, actionserver);

		// listen for action dispatch
		ros::Subscriber ds = nh.subscribe("/kcl_rosplan/action_dispatch", 1000, &KCL_rosplan::RPActionInterface::dispatchCallback, dynamic_cast<KCL_rosplan::RPActionInterface*>(&rpmb));
		rpmb.runActionInterface();

		return 0;
	}
```

The code is explained in detail below. First, the main method:
```C++
		...		
		// create PDDL action subscriber
		KCL_rosplan::RPMoveBase rpmb(nh, actionserver);

		// listen for action dispatch
		ros::Subscriber ds = nh.subscribe("/kcl_rosplan/action_dispatch", 1000, &KCL_rosplan::RPActionInterface::dispatchCallback, dynamic_cast<KCL_rosplan::RPActionInterface*>(&rpmb));
		rpmb.runActionInterface();
		...
```
The main method sets up a new ROS node and subscribes to the topic: `/kcl_rosplan/action_dispatch`. This topic is used to dispatch PDDL actions.

The constructor:
```C++
	/* constructor */
	RPMoveBase::RPMoveBase(ros::NodeHandle &nh, std::string &actionserver)
	 : message_store(nh), action_client(actionserver, true) {

		// costmap client
		clear_costmaps_client = nh.serviceClient<std_srvs::Empty>("/move_base/clear_costmaps");
	}
```
Sets up the action client for move\_base and the client to the clear costmaps service.

The dispatch callback:
```C++
		// get waypoint ID from action dispatch
		std::string wpID;
		bool found = false;
		for(size_t i=0; i<msg->parameters.size(); i++) {
			if(0==msg->parameters[i].key.compare("to")) {
				wpID = msg->parameters[i].value;
				found = true;
			}
		}
		if(!found) {
			ROS_INFO("KCL: (%s) aborting action dispatch; PDDL action missing required parameter ?to", params.name.c_str());
			return false;
		}
```
The parameters of the action are read from the dispatch message. For more details on the dispatch message see [action dispatch](f.-Planning-System#action-dispatch).

In our example the operator has the parameters `:parameters (?v - robot ?from ?to - waypoint)`. The waypoint "?to" is read from the message.

```C++
		// get pose from message store
		std::vector< boost::shared_ptr<geometry_msgs::PoseStamped> > results;
		if(message_store.queryNamed<geometry_msgs::PoseStamped>(wpID, results)) {
			...
```
The waypoint coordinates are fetched from the MongoDB store. For more details please refer to:<br/>
[mongodb\_store](http://wiki.ros.org/mongodb_store)

```C++
			// dispatch MoveBase action
			move_base_msgs::MoveBaseGoal goal;
			geometry_msgs::PoseStamped &pose = *results[0];
			goal.target_pose = pose;
			action_client.sendGoal(goal);
```
The move\_base action is enabled. Refer to [move_base]:<br/>
(http://wiki.ros.org/move_base).

```C++
				if(state == actionlib::SimpleClientGoalState::SUCCEEDED) {

					// publish feedback (achieved)
					return true;

				} else {

					// clear costmaps
					std_srvs::Empty emptySrv;
					clear_costmaps_client.call(emptySrv);

					// publish feedback (failed)
					return false;
				}
```
Once the action completes, the method returns true, or false. In the super class feedback will be sent to the Planning System. Either "action achieved" or "action failed".

#### CMakeLists

To compile the example component, edit the package CMakeLists.txt.

Include the following REQUIRED COMPONENTS in find\_package and as CATKIN\_DEPENDS in catkin\_package:
```
  diagnostic_msgs
  geometry_msgs
  move_base_msgs
  rosplan_dispatch_msgs
  rosplan_knowledge_msgs
  rosplan_planning_system
  actionlib
  mongodb_store
```

Add `include` in the include\_directories.

Declare the executables:
```
## Declare cpp executables
add_executable(rpmovebase src/RPMoveBase.cpp)
add_dependencies(rpmovebase ${catkin_EXPORTED_TARGETS})

## Specify libraries against which to link a library or executable target
target_link_libraries(rpmovebase ${catkin_LIBRARIES})
```

The full CMakeLists.txt is avaiable [in the repository ](https://github.com/KCL-Planning/ROSPlan/blob/master/rosplan_interface_movebase/CMakeLists.txt).
