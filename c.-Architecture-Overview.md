## ROSPlan architecture

This page will provide an overview of the ROSPlan architecture.

##### Table of Contents
* [Knowledge Management System](c.-Architecture-Overview#knowledge-management-system)
* [Planning System](c.-Architecture-Overview#planning-system)
* [ROSPlan Components](c.-Architecture-Overview#rosplan-components)
* [Package Descriptions](c.-Architecture-Overview#package-descriptions)

***

![architecture.png](https://ucarecdn.com/5366cb64-b64f-48af-82d6-8bb97ce2ef9c/)

***
### Knowledge Management System

The Knowledge Management system (KMS):

1. parses a PDDL 2.1 domain;
2. collates the model as a PDDL instance and real data;
3. provides services to access these data; and
4. automatically sends notifications to the Planning System when the currently dispatching plan has become invalidated.

A user will use the KMS to add goals and the initial state of the environment. This can be done by hand using the rqt interface, from a script, or as part of an automated system. (Example scripts can be found in `rosplan_demos/scripts`.) After which, the KMS is intended to be updated automatically from sensor data, through ROSPlan components (see below).

The KMS in ROSPlan is implemented in the _rosplan\_knowledge\_base_ package.

[ROS MongoDB](http://wiki.ros.org/mongodb_store) is used to store real data.

More detail on the KMS can be read on the page: [e. Knowledge Management System](e.-Knowledge-Management-System)

***
### Planning System

The Planning System:

1. automatically constructs PDDL problem instances;
2. passes the problem instances to the planner;
3. post-processes the planner output;
4. dispatches actions for execution; and
5. handles plan validity and replanning attempts.

The system will replan for various reasons, usually:

- an action has returned failure or timeout;
- the Knowledge Management System has sent a notification that the plan is no longer valid; or
- the preconditions of an impending action were not satisfied.

When replanning, the Planning System first reformulates the problem -- automatically generating a new problem instance for the current state.

A user will use the Planning System to initiate planning and execution. This can be done by calling the planning service, or through the rqt interface.

More detail on the Planning System can be read on the page: [f. Planning System](f.-Planning-System)

***
### ROSPlan Components

ROSPlan is intended to work with any robot platform. It connects to the platform through components. Components are used to:

1. connect PDDL actions dispatched by the Planning System to ROS action servers and other types of low level control; and
2. process sensor input and add or remove knowledge from the Knowledge Management System.

Components are intended to be lightweight and reusable. ROSPlan includes default components for popular ROS packages, such as [move_base](http://wiki.ros.org/move_base). This component exists in the `rosplan_interface_movebase` package.

A user will use existing components simply by running the required node. A user might also write their own components to connect a PDDL domain to the robot platform.

Details on writing a custom component can be read on the page: [g. Writing a Component](g.-Writing-a-Component)

### Package Descriptions

**_rosplan_**

The catkin meta-package.

**_rosplan\_rqt_**

The user interface for ROSPlan, as a collection of [rqt](http://wiki.ros.org/rqt) plugins.

**_rosplan\_demos_**

Launch files, start scripts, and rviz configs for various demos with ROSPlan, such as the turtlebot demo which you can try on this page: [b. Getting Started with ROSPlan]()

**_rosplan\_dispatch\_msgs_**

ROS messages for dispatching PDDL actions from the Planning System; providing action feedback to the Planning System; and communicating the plan.

**_rosplan\_knowledge\_msgs_**

Messages and services relating to the Knowledge Management System (KMS), such as: adding new knowledge; fetching the current state; add new goals; querying a condition on the current state.

In particular:
* KnowledgeUpdateService is used to add and remove items from the KMS.
* KnowledgeItem is used to store a single piece of knowledge, such as an object, fact, or function.

**_rosplan\_knowledge\_base_**

The part of the Knowledge Management System that stores the PDDL domain, model,  and goals. (MongoDB is used to store the real data.)

**_rosplan\_planning\_system_**

The Planning System node.

**_rosplan\_interface\_mapping_**

A component that interface ROSPlan with the [map_server](http://wiki.ros.org/map_server) package. This package generates probabilistic roadmaps and stores them in the Knowledge Management System as waypoint objects.

(This component is functional, but still under development.)

**_rosplan\_interface\_movebase_**

A component that links ROSPlan with the [move_base](http://wiki.ros.org/move_base) package. This converts "goto_waypoint" PDDL actions into move_base goals.