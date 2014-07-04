ROSPlan has three interfaces, and requires a domain file.
- The domain file (A) describes the object **types** in the environment, including any agent **types** and their capabilities. It does not specify any instances of these types.
- The first interface (B), between the planning system and the knowledge base, is used to build a model of the real environment. Object instances and their attributes are requested by the planning system and used to construct the planning problem.
- The second interface (C) is also between the planning system and the knowledge base. After generating a plan and during execution, the planning system informs the knowledge base of important object instances and attributes. If there is a change in this part of the environment, the knowledge base automatically notifies the planning system.
- The planning system handles the dispatching of actions. The third interface (D+E) is between the planning system and the controllers that carry out these actions.

![Diagram of the ROSPlan framework](https://raw.githubusercontent.com/KCL-Planning/ROSPlan/master/readme/framework.png)

#### (A) Planning domain

In the launch file: specify the path to a [PDDL2.1](https://www.jair.org/papers/paper1129.html) domain.
The following is an example of how to start the ROSPlan framework from a launch file.

```xml
<!-- planning system -->
<node name="planning_system" pkg="planning_system" type="planner" respawn="false" output="screen">

	<!-- path to domain file -->
	<param name="domain_path" value="$(find planning_system)/data/domain.pddl" />
	
	<!-- location to generate problem file -->
	<param name="problem_path" value="$(find planning_system)/data/problem.pddl" />
	
	<!-- directory for other generated files -->
	<param name="data_path" value="$(find planning_system)/data/" />

</node>
```

An example domain file is included in the "data" folder of the planning_system package:
[https://raw.githubusercontent.com/KCL-Planning/ROSPlan/master/planning_system/data/domain.pddl](https://raw.githubusercontent.com/KCL-Planning/ROSPlan/master/planning_system/data/domain.pddl)

The default domain_path is "data/domain.pddl". To run without a launch file ensure that you have created "domain.pddl" in the "planning_system/data" directory and use rosrun from the planning_system directory:
```
planning_system$ rosrun planning_system planner
```

#### (B) Building the initial environment

The planning system updates its model of the environment using the following services.

**4 ROS services:**

- /kcl_rosplan/get_instances
```
# PDDL problem generation; service(1/2):
# Get all instances of the type with the name 'typeName'.
string type_name
---
string[] instances
```

- /kcl_rosplan/get_instance_attributes
- /kcl_rosplan/get_domain_attributes
- /kcl_rosplan/get_current_goals
```
# PDDL problem generation; service(2/2):
# Get all attributes of an instance or domain predicate.
string type_name
string instance_name
string predicate_name
---
planning_knowledge_msgs/KnowledgeItem[] attributes
```

#### (C) Updating the environment

**2 ROS topics:**

- /kcl_rosplan/filter
- /kcl_rosplan/notification

#### (D) Action dispatch and feedback

**2 ROS topics:**

- /kcl_rosplan/actionDispatch
- /kcl_rosplan/actionFeedback

#### (E) [optional] Actionlib interface

**2 ROS topics:**

- /kcl_rosplan/actionDispatch
- /kcl_rosplan/actionFeedback