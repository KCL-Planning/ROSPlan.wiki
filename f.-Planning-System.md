## Planning System

The Planning System:

1. automatically constructs PDDL problem instances;
2. passes the problem instances to the planner;
3. post-processes the planner output;
4. dispatches actions for execution; and
5. handles plan validity and replanning attempts.

The Planning System can be controlled from the rqt interface, or through commands published on a ROS topic.

##### Table of contents

* [Launch](f.-Planning-System#launch)
* [Commands](f.-Planning-System#commands)
* [Dispatch](f.-Planning-System#dispatch)
 * [Plan dispatch](f.-Planning-System#plan-dispatch)
 * [Action dispatch](f.-Planning-System#action-dispatch)
 * [Action feedback](f.-Planning-System#action-feedback)

***
#### Launch

The Planning system can be launched from launch files in `rosplan_planning_system` package.

- planning\_system.launch launches the Planning System only.
- planning\_system\_knowledge.launch launches the Planning System and the Knowledge Management System (including ROS MongoDB).
- interfaced\_planning\_system.launch launches the Planning System, Knowledge Management System, and two interface components: `rosplan_interface_mapping` and `rosplan_interface_movebase`. This launch file is useful for the Turtlebot demo.

The required parameters:

* `planner_command`: command line argument used to call the planner. (Note that changing planner requires altering plan post-processing.)
* `domain_path`: path to the PDDL domain file.
* `data_path`: path in which automatically generated files should be placed (plan files, etc.)
* `problem_path`: path in which automatically generated PDDL problem file should be placed.
* `dispatch_on_completion`: if `true`, actions should be dispatched as soon as the previous action is completed. (Default `true`.) See **Plan dispatch** [below](f.-Planning-System#plan-dispatch) for more detail.
* `dispatch_concurrent`: if `true`, actions can be dispatched concurrently. (Default `false`.) See **Plan dispatch** [below](f.-Planning-System#plan-dispatch) for more detail.

Example launch configuration:
```
	<param name="domain_path" value="$(find rosplan_planning_system)/common/domain.pddl" />

	<!-- planning system -->
	<node name="rosplan_planning_system" pkg="rosplan_planning_system" type="planner" respawn="false" output="screen">
		<!-- directory for generated files -->
	    <param name="data_path" value="$(find rosplan_planning_system)/common/" />
	    <param name="problem_path" value="$(find rosplan_planning_system)/common/problem.pddl" />
		<!-- to run the planner -->
	    <param name="planner_command" value="timeout 10 $(find rosplan_planning_system)/common/bin/popf -n" />
	</node>
```

***
### Commands

The Planning System can be controlled through commands published on a ROS topic.

Topic name: `/kcl_rosplan/planning_commands`<br/>
Message Type: `std_msgs/String`

Commands are:

**"plan"**: The Planning System will begin planning and executing the mission.<br/>
**"pause"**: Toggles between the paused and dispatching states. While paused, no PDDL action will be dispatched. (Already dispatched actions may continue to execute, depending upon the low-level controllers.)<br/>
**"cancel"**: No new actions will be dispatched and the plan is discarded. The Planning System will wait for the "plan" command.<br/>

***
### Dispatch

PDDL Actions are dispatched and feedback returned through ROS topics. The Planning System will automatically handle action failure, missing action preconditions, and plan failure, by reformulating the problem instance and replanning.

#### Plan dispatch

The current plan is published on a ROS topic for debugging purposes.

Topic name: `kcl_rosplan/plan`<br/>
Message Type: `rosplan_dispatch_msgs/msg/CompletePlan.msg`
```
#completePlan message
ActionDispatch[] plan
```

The planning system dispatches the plan according to the strategy defined in the launch parameters. Specifically:

If "dispatch\_concurrent" is set `true` then no actions can be dispatched concurrently. Otherwise, actions can be dispatched concurrently.

If "dispatch\_on\_completion" is set `true` then actions are dispatched as soon as the preceding action in the plan is completed. Otherwise, actions are dispatched on their estimated dispatch time.

The behavior of dispatch depends on the combination of these values.

_dispatch\_concurrent && dispatch\_on\_completion_<br/>
Actions are dispatched all at once. (This is probably not desirable.)

_!dispatch\_concurrent && dispatch\_on\_completion_<br/>
Actions are dispatched as soon as the previous action is completed. This is generally acceptable for sequential problems.

_!dispatch\_concurrent && !dispatch\_on\_completion_<br/>
Actions are dispatched at the time they are scheduled in the plan, or as soon as the previous actions completes -- whichever comes **later**. This is a good option for domains with no concurrent actions, but other temporal constraints.

_dispatch\_concurrent && !dispatch\_on\_completion_<br/>
Actions are dispatched at the time they are scheduled in the plan. If the preconditions are not yet achieved, then the plan fails and the system replans. This is the best option for temporal domains with concurrency, but not very robust.

#### Action dispatch

Topic name: `kcl_rosplan/action_dispatch`<br/>
Message Type: `rosplan_dispatch_msgs/msg/ActionDispatch.msg`
```
#actionDispatch message
int32 action_id
string name
diagnostic_msgs/KeyValue[] parameters
float32 duration
float32 dispatch_time
```

Message description:

* `action_id`: a unique identifying integer for this action.
* `name`: matches the name of the PDDL operator.
* `parameters`: map operator parameter label to object instance name.
* `duration`: the estimated duration of this action in seconds.
* `dispatch_time`: the estimated dispatch time of this action, in seconds since the beginning of this plan. (Note that when the system replans, then the dispatch time of the next action will be 0.)

#### Action feedback

Topic name: `kcl_rosplan/action_feedback`<br/>
Message Type: `rosplan_dispatch_msgs/msg/ActionFeedback.msg`
```
#actionFeedback message
int32 action_id
string status
diagnostic_msgs/KeyValue[] information
```
Message description:

* `action_id`: a unique identifying integer for this action.
* `status`: the status of this action. There are some special cases described below.
* `information`: additional information, by default not used in ROSPlan.

Status:

"action\_enabled" informs ROSPlan that the action has been recieved by a controller and is underway. <br/>
"action\_achieved" informs ROSPlan that the controller is finished and the action was successful. <br/>
"action\_failed" informs ROSPlan that the controller is finished and the action failed. <br/>
