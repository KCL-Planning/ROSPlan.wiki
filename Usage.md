![Diagram of the ROSPlan framework](https://raw.githubusercontent.com/KCL-Planning/ROSPlan/master/readme/framework.png)

#### (A) Planning domain

In the launch file: specify the path to a PDDL2.1(https://www.jair.org/papers/paper1129.html) domain.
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

#### (B) Building the initial environment

**2 ROS services:**

- /kcl_rosplan/get_instances
- /kcl_rosplan/get_instance_attributes
- /kcl_rosplan/get_domain_attributes
- /kcl_rosplan/get_current_goals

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