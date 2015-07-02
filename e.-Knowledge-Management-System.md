## Knowledge Management System

The Knowledge Management system (KMS):

1. parses a PDDL 2.1 domain;
1. collates the model as a PDDL instance and real data;
1. provides services to access these data; and
1. automatically sends notifications to the Planning System when the currently dispatching plan has become invalidated.

for more information about MongoDB store, see documentation at [http://wiki.ros.org/mongodb_store](http://wiki.ros.org/mongodb_store).

##### Table of Contents
* [Launch](e.-Knowledge-Management-System#launch)
* [Knowledge Update Services](e.-Knowledge-Management-System#knowledge-update-services)
 * [Adding Goals](e.-Knowledge-Management-System#adding-goals)
 * [Adding Object Instances](e.-Knowledge-Management-System#adding-object-instances)
 * [Removing Object Instances](e.-Knowledge-Management-System#removing-object-instances)
* [Knowledge Query Services](e.-Knowledge-Management-System#knowledge-query-services)
 * [Domain](e.-Knowledge-Management-System#domain)
 * [Current State](e.-Knowledge-Management-System#current-state)
 * [Condition Query](e.-Knowledge-Management-System#condition-query)

***
### Launch

The Knowledge Management System can be launched from the launch file in the `rosplan_knowledge_base` package.

The required parameters:
* `domain_path`: path to the domain file.

Example launch configuration:
```
	<param name="domain_path" value="$(find rosplan_planning_system)/common/domain.pddl" />

	<!-- knowledge base -->
	<node name="rosplan_knowledge_base" pkg="rosplan_knowledge_base" type="knowledgeBase" respawn="false" output="screen">
	</node>

	<!-- scene database (MongoDB) -->
	<node name="rosplan_scene_base" pkg="mongodb_store" type="mongodb_server.py" respawn="false" output="screen">
	    <param name="database_path" value="$(find rosplan_knowledge_base)/common/mongoDB" />
	</node>
	<node name="rosplan_scene_message_store" pkg="mongodb_store" type="message_store_node.py" respawn="false" output="screen">
	</node>
```

***
### Knowledge Update Services

The Knowledge Management System (KMS) stores PDDL objects, facts, functions, and goals. These are updated through a service:

service name: `/kcl_rosplan/update_knowledge_base`<br/>
service type: `rosplan_knowledge_msgs/srv/KnowledgeUpdateService.srv`
```
# Knowledge building; service(1/1):
# Add or remove attributes of a domain predicate or function.
uint8 ADD_KNOWLEDGE = 0
uint8 ADD_GOAL = 1
uint8 REMOVE_KNOWLEDGE = 2
uint8 REMOVE_GOAL = 3

uint8 update_type
rosplan_knowledge_msgs/KnowledgeItem knowledge
---
bool success
```
where `KnowledgeItem` is `rosplan_knowledge_msgs/msg/KnowledgeItem.msg`
```
# A knowledge item used to represent a piece of the world model in ROSPlan
uint8 INSTANCE = 0
uint8 FACT = 1
uint8 FUNCTION = 2

uint8 knowledge_type

# instance knowledge_type
string instance_type
string instance_name

# attribute knowledge_type
string attribute_name
diagnostic_msgs/KeyValue[] values

# function value
float64 function_value
```
A Knowledge Item represents one PDDL object, fact, or function. The `KeyValue` array values are "PDDL parameter name" -> "object name".

The KMS can be updated by hand through the rqt interface. Below are some examples of updating the KMS in bash and c++.

#### Adding Goals

With the PDDL predicate `(visited ?wp)`, we want to add the goal: `(visited wp0)`.

Bash:
```Shell
rosservice call /kcl_rosplan/update_knowledge_base "update_type: 1
knowledge:
  knowledge_type: 1
  instance_type: ''
  instance_name: ''
  attribute_name: 'visited'
  values:
  - {key: 'wp', value: 'wp0'}
  function_value: 0.0"
```

C++:
```c++
#include <rosplan_knowledge_msgs/KnowledgeUpdateService.h>
#include <rosplan_knowledge_msgs/KnowledgeItem.h>
```
```c++
	// service client
	ros::ServiceClient knowledge_update_client = nh.serviceClient<rosplan_knowledge_msgs::KnowledgeUpdateService>("/kcl_rosplan/update_knowledge_base");

	// Setup the goal.
	rosplan_knowledge_msgs::KnowledgeItem visited_goal;
	visited_goal.knowledge_type = rosplan_knowledge_msgs::KnowledgeItem::FACT;
	visited_goal.attribute_name = "visited";
	diagnostic_msgs::KeyValue kv;
	kv.key = "wp";
	kv.value = "wp0";
	visited_goal.values.push_back(kv);
			
	// Add the goal.
	rosplan_knowledge_msgs::KnowledgeUpdateService add_goal;
	add_goal.request.update_type = rosplan_knowledge_msgs::KnowledgeUpdateService::Request::ADD_GOAL;
	add_goal.request.knowledge = visited_goal;
	
	if (!knowledge_update_client.call(add_goal)) {
		ROS_ERROR("Could not add the goal");
	}
```

#### Adding Object Instances

We want to add the PDDL object `kenny - robot`

Bash:
```Shell
rosservice call /kcl_rosplan/update_knowledge_base "update_type: 0
knowledge:
  knowledge_type: 0
  instance_type: 'robot'
  instance_name: 'kenny'
  attribute_name: ''
  function_value: 0.0";
```

C++:
```c++
#include <rosplan_knowledge_msgs/KnowledgeUpdateService.h>
#include <rosplan_knowledge_msgs/KnowledgeItem.h>
```
```c++
	// service client
	ros::ServiceClient knowledge_update_client = nh.serviceClient<rosplan_knowledge_msgs::KnowledgeUpdateService>("/kcl_rosplan/update_knowledge_base");

	// Setup the object.
	rosplan_knowledge_msgs::KnowledgeItem kenny_object;
	kenny_object.knowledge_type = rosplan_knowledge_msgs::KnowledgeItem::INSTANCE;
	kenny_object.instance_type = "robot";
	kenny_object.instance_name = "kenny";
			
	// Add the object.
	rosplan_knowledge_msgs::KnowledgeUpdateService add_instance;
	add_instance.request.update_type = rosplan_knowledge_msgs::KnowledgeUpdateService::Request::ADD_KNOWLEDGE;
	add_instance.request.knowledge = kenny_object;
	
	if (!knowledge_update_client.call(add_instance)) {
		ROS_ERROR("Could not add the instance");
	}
```
#### Removing Object Instances

When removing object instances:
* If the instance_name field is left blank, then **all** instances of the matching type are removed.
* When an object instance is removed, all facts and functions involving that object are also removed.

We want to remove object `wp0 - waypoint`

Bash:
```Shell
rosservice call /kcl_rosplan/update_knowledge_base "update_type: 2
knowledge:
  knowledge_type: 0
  instance_type: 'waypoint'
  instance_name: 'wp0'
  attribute_name: ''
  function_value: 0.0";
```

C++:
```c++
#include <rosplan_knowledge_msgs/KnowledgeUpdateService.h>
#include <rosplan_knowledge_msgs/KnowledgeItem.h>
```
```c++
	// service client
	ros::ServiceClient knowledge_update_client = nh.serviceClient<rosplan_knowledge_msgs::KnowledgeUpdateService>("/kcl_rosplan/update_knowledge_base");

	// Setup the object.
	rosplan_knowledge_msgs::KnowledgeItem waypoint_object;
	waypoint_object.knowledge_type = rosplan_knowledge_msgs::KnowledgeItem::INSTANCE;
	waypoint_object.instance_type = "waypoint";
	waypoint_object.instance_name = "wp0";
			
	// Remove the object.
	rosplan_knowledge_msgs::KnowledgeUpdateService remove_instance;
	remove_instance.request.update_type = rosplan_knowledge_msgs::KnowledgeUpdateService::Request::REMOVE_KNOWLEDGE;
	remove_instance.request.knowledge = waypoint_object;
	
	if (!knowledge_update_client.call(remove_instance)) {
		ROS_ERROR("Could not remove the instance");
	}
```

***
### Knowledge Query Services

The Knowledge Management System (KMS) provides services for fetching knowledge about the *domain*, and the *current state* (and goals). In addition the KMS can be queried to check a conditional statement against the current state.

The rqt interface uses these services to display the current state. The Planning System uses these services during problem instance construction and plan dispatch.

#### Domain

Information about the PDDL domain can be fetched with these services. Currently you can fetch a list of PDDL types, operators, predicates, and functions.

service name: `/kcl_rosplan/get_domain_types`<br/>
service type: `rosplan_knowledge_msgs/srv/GetDomainTypeService.srv`
```
# Fetching the Domain (1/3):
# Get all types in the domain.

---
string[] types
```

service name: `/kcl_rosplan/get_domain_operators`<br/>
service type: `rosplan_knowledge_msgs/srv/GetDomainOperatorService.srv`
```
# Fetching the Domain (2/3):
# Get all operators in the domain.

---
rosplan_knowledge_msgs/DomainFormula[] operators
```

service name: `/kcl_rosplan/get_domain_predicates`<br/>
service name: `/kcl_rosplan/get_domain_functions`<br/>
service type: `rosplan_knowledge_msgs/srv/GetDomainAttributeService.srv`
```
# Fetching the Domain (3/3):
# Get all predicates or functions in the domain.

---
rosplan_knowledge_msgs/DomainFormula[] items
```

where above, `DomainFormula` is `rosplan_knowledge_msgs/msg/DomainFormula.msg`
```
# A knowledge item used to represent an atomic formula from the domain.
# typed_parameters matches label -> type
string name
diagnostic_msgs/KeyValue[] typed_parameters
```

#### Current state

Information about the current state and goals can be fetched from these services.

service name: `/kcl_rosplan/get_current_instances`<br/>
service type: `rosplan_knowledge_msgs/srv/GetInstanceService.srv`
```
# PDDL problem generation; service(1/2):
# Get all instances of the type with the name 'typeName'.
string type_name
---
string[] instances
```

service name: `/kcl_rosplan/get_current_knowledge`<br/>
service name: `/kcl_rosplan/get_current_goals`<br/>
service type: `rosplan_knowledge_msgs/srv/GetAttributeService.srv`
```
# PDDL problem generation; service(2/2):
# Get all facts (or functions) by predicate name (or function name).
string predicate_name
---
rosplan_knowledge_msgs/KnowledgeItem[] attributes
```

#### Condition Query

This service is used to check whether a given set of instance, facts, and functions are present in the current state. The service returns `true` if all are present, otherwise it will return a list of the missing elements.

This service is under development to add:
* query inequalities between functions;
* disjunctive conditions
* negative conditions

service name: `/kcl_rosplan/query_knowledge_base`<br/>
service type: `rosplan_knowledge_msgs/srv/GetAttributeService.srv`
```
# symbolic model query (1/1)

rosplan_knowledge_msgs/KnowledgeItem[] knowledge
---
bool all_true
rosplan_knowledge_msgs/KnowledgeItem[] false_knowledge
```