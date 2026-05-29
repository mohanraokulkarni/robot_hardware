# Robot Understand

## Purpose
This document summarizes the ROS2 topic and node architecture for the workspace, covering both simulation and hardware flows. It is centered on the exact topics used in this repo: `/robot_description`, `/clock`, `/cmd_vel`, `/cmd_vel_joy`, `/cmd_vel_tracker`, `/diff_cont/cmd_vel_unstamped`, `/diffbot_base_controller/cmd_vel_unstamped`, `/diff_drive_controller/cmd_vel_unstamped`, `/joint_states`, and `/joy`.

## Key ROS2 nodes
- `robot_state_publisher`
  - publishes URDF and TF from `/robot_description`
- `joy_node`
  - reads joystick input and publishes `/joy`
- `teleop_node`
  - converts joystick messages into `/cmd_vel_joy`
- `twist_mux`
  - merges velocity sources and routes output to controller command topics
- `controller_manager`
  - manages ROS2 control controllers
- `spawner` nodes
  - starts controllers such as `diff_cont`, `joint_broad`, and `diffbot_base_controller`
- `ros_gz_bridge`
  - bridges Gazebo simulation time to `/clock`
- `diffdrive_arduino` hardware interface
  - provides the Arduino-based ros2_control interface for real robot hardware

## Simulation node/topic flow
1. `robot_state_publisher` publishes the robot URDF to `/robot_description`.
2. `ros_gz_bridge` bridges simulation time into `/clock`.
3. `joy_node` publishes joystick state to `/joy`.
4. `teleop_node` maps its internal `/cmd_vel` output to `/cmd_vel_joy`.
5. `twist_mux` accepts `/cmd_vel_joy` and optional `/cmd_vel_tracker` input, then publishes merged commands as `/diff_cont/cmd_vel_unstamped`.
6. `controller_manager` runs simulation controllers:
   - `diff_cont` subscribes to `/diff_cont/cmd_vel_unstamped`
   - `joint_broad` publishes joint state updates to `/joint_states`
7. Simulation components consume `/clock` for time synchronization and `/robot_description` for spawned robot setup.

## Hardware node/topic flow
1. Hardware launches can use the `diffdrive_arduino` interface and ros2_control.
2. `teleop_node` still writes `/cmd_vel_joy` from `/joy`.
3. In hardware mode, `/cmd_vel` may be the generic command topic for controller input.
4. `diffbot_base_controller` may subscribe to `/diffbot_base_controller/cmd_vel_unstamped`.
5. `diffdrive_arduino` setups may also remap `/diff_drive_controller/cmd_vel_unstamped` to `/cmd_vel`.
6. `controller_manager` and `spawner` start hardware controllers that publish `/joint_states`.

## Topic remappings
- `teleop_node` remaps `/cmd_vel` to `/cmd_vel_joy`
- `twist_mux` remaps `/cmd_vel_out` to `/diff_cont/cmd_vel_unstamped`
- `diffdrive_arduino` hardware launch can remap `/diff_drive_controller/cmd_vel_unstamped` to `/cmd_vel`
- `/cmd_vel_tracker` is configured as a secondary twist source for autonomous tracking
- On some hardware launch files, `/diffbot_base_controller/cmd_vel_unstamped` is the controller input topic

## Controller topics
- `/diff_cont/cmd_vel_unstamped`
  - main sim controller command topic
- `/diffbot_base_controller/cmd_vel_unstamped`
  - hardware diffbot controller command topic
- `/diff_drive_controller/cmd_vel_unstamped`
  - alternate controller command topic used by diffdrive_arduino launch
- `/joint_states`
  - published by controller state and joint broadcasters
- `/cmd_vel`
  - generic velocity topic and teleop source
- `/cmd_vel_joy`
  - joystick teleop output
- `/cmd_vel_tracker`
  - tracker/autonomy command source
- `/robot_description`
  - robot URDF source for spawn and TF
- `/clock`
  - sim time source from `ros_gz_bridge`
- `/joy`
  - joystick input source

## Helpful ROS2 CLI checks
- `ros2 node list`
- `ros2 topic list`
- `ros2 topic echo /clock`
- `ros2 topic echo /joy`
- `ros2 topic echo /cmd_vel_joy`
- `ros2 topic echo /joint_states`
- `ros2 topic echo /diff_cont/cmd_vel_unstamped`
- `ros2 topic info -v /cmd_vel`
- `ros2 run controller_manager spawner diff_cont`
- `ros2 run controller_manager spawner joint_broad`
- `ros2 run controller_manager spawner diffbot_base_controller`
- `ros2 control list_controllers`
