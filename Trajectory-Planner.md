The Trajectory planner expects a Path.msg on the topic "path" containing a list of Waypoint.msg.
It will always steer towards the first waypoint.
### Waypoint.msg
| Type | Name | Description |
| -------- | ------- | ------- |
| geometry_msgs/Pose | pose | Position of the waypoint |
| std_msgs/Bool | stop | Stop flag, if true, the car will stop at the waypoint |

### Path.msg
| Type | Name | Description |
| -------- | ------- | ------- |
| Header | header | Header |
| car_msgs/Waypoint[] | wps | List of wps |

For now the "path" is a list of hardcoded waypoints.

# How to launch
This will launch the trajectory_planner and the hardcoded path_planner, so the car will start moving.\
`roslaunch trajectory_planner trajectory_planner.launch`


