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
1. optionally does something; and finally,
1. publishes feedback "action achieved" or "action failed" on the topic: `kcl_rosplan/action_feedback`.

In general writing an action component may vary greatly depending on the action to be executed.

As an example we are writing a component to pass the PDDL action "goto\_waypoint" to the move\_base simple action server. The tutorial will focus on the code that is common to all action components.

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

These packages contain the PDDL action dispatch and feedback messages, and the Knowledge Management System services.

#### Header file

Create a folder for include files. From the package folder:
```
mkdir -p include/rosplan_interface_movebase/ 
```

and create a new header file: "include/rosplan\_interface\_movebase/RPMoveBase.h"

_RPMoveBase.h_:
```C++
#ifndef KCL_movebase
#define KCL_movebase

#include <ros/ros.h>
#include <vector>
#include <iostream>
#include <fstream>
#include <boost/foreach.hpp>
#include <actionlib/client/simple_action_client.h>
#include "rosplan_dispatch_msgs/ActionDispatch.h"
#include "rosplan_dispatch_msgs/ActionFeedback.h"
#include "move_base_msgs/MoveBaseAction.h"
#include "mongodb_store/message_store.h"
#include "geometry_msgs/PoseStamped.h"
#include "rosplan_knowledge_msgs/KnowledgeItem.h"
#include "rosplan_knowledge_msgs/KnowledgeUpdateService.h"
#include "std_srvs/Empty.h"

/**
 * This file defines the RPMoveBase class.
 * RPMoveBase is used to connect ROSPlan to the MoveBase library.
 * PDDL "goto_waypoint" actions become "move_base_msgs::MoveBase" actions.
 * Waypoint goals are fetched by name from the SceneDB (implemented by mongoDB).
 */
namespace KCL_rosplan {

	class RPMoveBase
	{

	private:

		mongodb_store::MessageStoreProxy message_store;
		actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> action_client;
		ros::Publisher action_feedback_pub;
		ros::ServiceClient update_knowledge_client;
		ros::ServiceClient clear_costmaps_client;

	public:

		/* constructor */
		RPMoveBase(ros::NodeHandle &nh, std::string &actionserver);

		/* listen to and process action_dispatch topic */
		void dispatchCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg);
	};
}
#endif
```

The code is described in detail below.


The top of the file includes:
```C++
...
#include <ros/ros.h>
#include <actionlib/client/simple_action_client.h>
...
#include "move_base_msgs/MoveBaseAction.h"
#include "geometry_msgs/PoseStamped.h"
...
#include "rosplan_dispatch_msgs/ActionDispatch.h"
#include "rosplan_dispatch_msgs/ActionFeedback.h"
...
#include "mongodb_store/message_store.h"
...
#include "rosplan_knowledge_msgs/KnowledgeItem.h"
#include "rosplan_knowledge_msgs/KnowledgeUpdateService.h"
```
1. **standard ROS library files;**
2. the move\_base action message and pose message;
3. **PDDL action dispatch and feedback messages;**
4. libraries for querying mongoDB; and
5. Knowledge Management System messages.

The items in bold are those that are necessary for **any** action component. The others are needed for the move\_base action component.

The declared class contains:
```C++
		mongodb_store::MessageStoreProxy message_store;
		actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> action_client;
		ros::Publisher action_feedback_pub;
		ros::ServiceClient update_knowledge_client;
		ros::ServiceClient clear_costmaps_client;
```
1. a message store object for accessing MongoDB;
2. the move\_base action client object;
3. **a publisher for PDDL action feedback;**
4. a Knowledge Management System service client;
5. a service client to clear costmaps (see [map\_server](http://wiki.ros.org/map_server)).

The item in bold is necessary for **any** action component. The others are needed for the move\_base action component.

It also contains:
```C++
		/* constructor */
		RPMoveBase(ros::NodeHandle &nh, std::string &actionserver);

		/* listen to and process action_dispatch topic */
		void dispatchCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg);
```
The class constructor and dispatch callback method. The dispatch callback method will be called when **any** PDDL action is disptached.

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
		
		// knowledge interface
		update_knowledge_client = nh.serviceClient<rosplan_knowledge_msgs::KnowledgeUpdateService>("/kcl_rosplan/update_knowledge_base");

		// costmap client
		clear_costmaps_client = nh.serviceClient<std_srvs::Empty>("/move_base/clear_costmaps");

		// create the action client
		ROS_INFO("KCL: (MoveBase) waiting for action server to start on %s", actionserver.c_str());
		action_client.waitForServer();
		
		// create the action feedback publisher
		action_feedback_pub = nh.advertise<rosplan_dispatch_msgs::ActionFeedback>("/kcl_rosplan/action_feedback", 10, true);
	}

	/* action dispatch callback */
	void RPMoveBase::dispatchCallback(const rosplan_dispatch_msgs::ActionDispatch::ConstPtr& msg) {

		// ignore non-goto-waypoint actions
		if(0!=msg->name.compare("goto_waypoint")) return;

		ROS_INFO("KCL: (MoveBase) action recieved");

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
			ROS_INFO("KCL: (MoveBase) aborting action dispatch; malformed parameters");
			return;
		}
		
		// get pose from message store
		std::vector< boost::shared_ptr<geometry_msgs::PoseStamped> > results;
		if(message_store.queryNamed<geometry_msgs::PoseStamped>(wpID, results)) {
			if(results.size()<1) {
				ROS_INFO("KCL: (MoveBase) aborting action dispatch; no matching wpID %s", wpID.c_str());
				return;
			}
			if(results.size()>1)
				ROS_INFO("KCL: (MoveBase) multiple waypoints share the same wpID");

			// dispatch MoveBase action
			move_base_msgs::MoveBaseGoal goal;
			geometry_msgs::PoseStamped &pose = *results[0];
			goal.target_pose = pose;
			goal.target_pose.pose.orientation.w = 1;
			action_client.sendGoal(goal);

			// publish feedback (enabled)
			rosplan_dispatch_msgs::ActionFeedback fb;
			fb.action_id = msg->action_id;
			fb.status = "action enabled";
			action_feedback_pub.publish(fb);

			bool finished_before_timeout = action_client.waitForResult(ros::Duration(5*msg->duration));
			if (finished_before_timeout) {

				actionlib::SimpleClientGoalState state = action_client.getState();
				ROS_INFO("KCL: (MoveBase) action finished: %s", state.toString().c_str());

				if(state == actionlib::SimpleClientGoalState::SUCCEEDED) {

					// remove old robot_at
					rosplan_knowledge_msgs::KnowledgeUpdateService updatePredSrv;
					updatePredSrv.request.knowledge.knowledge_type = rosplan_knowledge_msgs::KnowledgeItem::FACT;
					updatePredSrv.request.update_type = rosplan_knowledge_msgs::KnowledgeUpdateService::Request::REMOVE_KNOWLEDGE;
					updatePredSrv.request.knowledge.attribute_name = "robot_at";
					diagnostic_msgs::KeyValue pair;
					pair.key = "v";
					pair.value = "kenny";
					updatePredSrv.request.knowledge.values.push_back(pair);
					update_knowledge_client.call(updatePredSrv);

					// predicate robot_at
					updatePredSrv.request.update_type = rosplan_knowledge_msgs::KnowledgeUpdateService::Request::ADD_KNOWLEDGE;
					updatePredSrv.request.knowledge.attribute_name = "robot_at";
					diagnostic_msgs::KeyValue pairWP;
					pairWP.key = "wp";
					pairWP.value = wpID;
					updatePredSrv.request.knowledge.values.push_back(pairWP);
					update_knowledge_client.call(updatePredSrv);

					ros::Rate big_rate(0.5);
					big_rate.sleep();

					// publish feedback (achieved)
					rosplan_dispatch_msgs::ActionFeedback fb;
					fb.action_id = msg->action_id;
					fb.status = "action achieved";
					action_feedback_pub.publish(fb);

				} else {

					// clear costmaps
					std_srvs::Empty emptySrv;
					clear_costmaps_client.call(emptySrv);

					// publish feedback (failed)
					rosplan_dispatch_msgs::ActionFeedback fb;
					fb.action_id = msg->action_id;
					fb.status = "action failed";
					action_feedback_pub.publish(fb);
				}

			} else {

				action_client.cancelAllGoals();

				// publish feedback (failed)
				 rosplan_dispatch_msgs::ActionFeedback fb;
				fb.action_id = msg->action_id;
				fb.status = "action failed";
				action_feedback_pub.publish(fb);

				ROS_INFO("KCL: (MoveBase) action timed out");

			}

		} else ROS_INFO("KCL: (MoveBase) aborting action dispatch; query to sceneDB failed");
	}
} // close namespace

	/*-------------*/
	/* Main method */
	/*-------------*/

	int main(int argc, char **argv) {

		ros::init(argc, argv, "rosplan_interface_movebase");
		ros::NodeHandle nh;

		std::string actionserver;
		nh.param("action_server", actionserver, std::string("/move_base"));

		// create PDDL action subscriber
		KCL_rosplan::RPMoveBase rpmb(nh, actionserver);
	
		// listen for action dispatch
		ros::Subscriber ds = nh.subscribe("/kcl_rosplan/action_dispatch", 1000, &KCL_rosplan::RPMoveBase::dispatchCallback, &rpmb);
		ROS_INFO("KCL: (MoveBase) Ready to receive");

		ros::spin();
		return 0;
	}
```

The code is explained in detail below. First, the main method:
```C++
		...		
		// create PDDL action subscriber
		KCL_rosplan::RPMoveBase rpmb(nh, actionserver);
	
		// listen for action dispatch
		ros::Subscriber ds = nh.subscribe("/kcl_rosplan/action_dispatch", 1000, &KCL_rosplan::RPMoveBase::dispatchCallback, &rpmb);

		...
```
The main method sets up a new ROS node and subscribes to the topic: `/kcl_rosplan/action_dispatch`. This topic is used to dispatch PDDL actions.

The constructor:
```C++
		...
		// knowledge interface
		update_knowledge_client = nh.serviceClient<rosplan_knowledge_msgs::KnowledgeUpdateService>("/kcl_rosplan/update_knowledge_base");
		...
		// create the action feedback publisher
		action_feedback_pub = nh.advertise<rosplan_dispatch_msgs::ActionFeedback>("/kcl_rosplan/action_feedback", 10, true);
```
The constructor sets up the client to the Knowledge Management System Service (KMS). This service client will be used to update the PDDL model in the KMS.

Then, the action feedback publisher is set up, on the topic `/kcl_rosplan/action_feedback`.

The dispatch callback:
```C++
		...
		// ignore non-goto-waypoint actions
		if(0!=msg->name.compare("goto_waypoint")) return;

		ROS_INFO("KCL: (MoveBase) action recieved");
```
All PDDL actions are dispatched on this topic. This action component is only interested in "goto\_waypoint" actions. This code ensures other actions are ignored.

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
			ROS_INFO("KCL: (MoveBase) aborting action dispatch; malformed parameters");
			return;
		}
```
The parameters of the action are read from the dispatch message. For more details on the dispatch message see [action dispatch](f.-Planning-System#action-dispatch).

In our example the operator has the parameters `:parameters (?v - robot ?from ?to - waypoint)`. The waypoint "?to" is read from the message.

```C++
		// get pose from message store
		std::vector< boost::shared_ptr<geometry_msgs::PoseStamped> > results;
		if(message_store.queryNamed<geometry_msgs::PoseStamped>(wpID, results)) {
			// dispatch MoveBase action
			...
```
The waypoint coordinates are fetched from the MongoDB store, and the move\_base action is enabled. For more details on these parts please refer to:<br/>
[mongodb\_store](http://wiki.ros.org/mongodb_store)
[move_base](http://wiki.ros.org/move_base)

```C++
			// publish feedback (enabled)
			rosplan_dispatch_msgs::ActionFeedback fb;
			fb.action_id = msg->action_id;
			fb.status = "action enabled";
			action_feedback_pub.publish(fb);
```
The "action enabled" status is sent as feedback to the Planning System. This lets the Planning System know that the PDDL action is being executed.

For more detail on action feedback, see [action feedback](f.-Planning-System#action-feedback).

```C++
				if(state == actionlib::SimpleClientGoalState::SUCCEEDED) {
					...
					// publish feedback (achieved)
					rosplan_dispatch_msgs::ActionFeedback fb;
					fb.action_id = msg->action_id;
					fb.status = "action achieved";
					action_feedback_pub.publish(fb);

				} else {
					...
					// publish feedback (failed)
					rosplan_dispatch_msgs::ActionFeedback fb;
					fb.action_id = msg->action_id;
					fb.status = "action failed";
					action_feedback_pub.publish(fb);
				}
```
Once the action completes feedback is sent to the Planning System. Either "action achieved" or "action failed".

```C++
				...
				action_client.cancelAllGoals();

				// publish feedback (failed)
				 rosplan_dispatch_msgs::ActionFeedback fb;
				fb.action_id = msg->action_id;
				fb.status = "action failed";
				action_feedback_pub.publish(fb);

				ROS_INFO("KCL: (MoveBase) action timed out");
				...
```
If the move\_base action is timed-out, our component will simply report action failure.

#### CMakeLists

To compile the example component, edit the package CMakeLists.txt.

Include the following REQUIRED COMPONENTS in find\_package and as CATKIN\_DEPENDS in catkin\_package:
```
diagnostic_msgs
geometry_msgs
move_base_msgs
rosplan_dispatch_msgs
rosplan_knowledge_msgs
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
