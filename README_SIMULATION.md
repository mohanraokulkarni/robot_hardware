# Articubot One Technical Setup and Simulation

This file provides a detailed technical setup path from initial environment preparation through Gazebo simulation launch.

## 1. Environment prerequisites
Recommended OS: Ubuntu 22.04 with ROS 2 Humble.

### Install tools and ROS 2
```bash
sudo apt update
sudo apt install -y build-essential cmake python3-colcon-common-extensions python3-rosdep python3-vcstool git ros-humble-desktop
```

### Install simulation and control packages
```bash
sudo apt install -y ros-humble-ros-gz ros-humble-ros-gz-bridge ros-humble-gz-ros2-control ros-humble-ros2-control ros-humble-controller-manager ros-humble-diff-drive-controller ros-humble-joint-state-broadcaster ros-humble-robot-state-publisher ros-humble-joint-state-publisher ros-humble-twist-mux ros-humble-joy ros-humble-teleop-twist-joy ros-humble-xacro
```

### Initialize rosdep
```bash
sudo rosdep init
rosdep update
```

## 2. Create and populate the workspace
```bash
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src
git clone https://github.com/joshnewans/articubot_one.git
git clone https://github.com/joshnewans/diffdrive_arduino.git -b humble
git clone https://github.com/joshnewans/serial.git
```

## 3. Build the workspace
```bash
cd ~/robot_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## 4. Package overview
- `src/articubot_one`: robot description, URDF, controller configs, launch files
- `src/diffdrive_arduino`: Arduino motor interface and hardware launch support
- `src/serial`: serial communication utilities

## 5. Simulation launch details
Launch the simulation with:
```bash
ros2 launch articubot_one launch_sim.launch.py
```

### What the launch file does
- includes `rsp.launch.py` to generate the robot URDF from `src/articubot_one/description/robot.urdf.xacro`
- sets `use_ros2_control:=true` and `sim_mode:=true` for simulated controller hardware
- starts Gazebo via `ros_gz_sim`
- starts `ros_gz_bridge` for `/clock` bridging
- creates the robot entity from the `robot_description` topic
- starts the `diff_cont` and `joint_broad` controllers after robot creation
- runs `twist_mux` to route command velocity topics

### Controller config files
- `src/articubot_one/config/my_controllers.yaml`: declares `diff_cont` and `joint_broad`
- `src/articubot_one/config/gaz_ros2_ctl_use_sim.yaml`: enforces `use_sim_time: true` for controller manager

### Robot state publisher launch
`src/articubot_one/launch/rsp.launch.py` uses `xacro` to process the URDF and publish `robot_description`. It passes parameters for `use_ros2_control`, `sim_mode`, `simulator`, and `enable_sensors`.

## 6. Verify simulation and ROS interfaces
### Check nodes and topics
```bash
ros2 node list
ros2 topic list
ros2 topic list | grep -E 'clock|cmd_vel|odom|joint_states|tf'
```

### Confirm controller state
```bash
ros2 control list_controllers
```
If controllers are not active, spawn them manually:
```bash
ros2 run controller_manager spawner diff_cont
ros2 run controller_manager spawner joint_broad
```

### Confirm simulation time
```bash
ros2 topic echo /clock
```

## 7. Teleoperation
Use joystick launch or keyboard teleop:
```bash
ros2 launch articubot_one joystick.launch.py
```

Or open a new terminal and run keyboard teleop:
```bash
source ~/robot_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

Once simulation is running, verify the control values and state topics:
```bash
ros2 topic list | grep -E 'cmd_vel|odom|joint_states|clock'
ros2 topic echo /cmd_vel_joy
ros2 topic echo /diff_cont/odom
ros2 topic echo /joint_states
```

## 8. Recommended verification
- `ros2 topic echo /diff_cont/odom`
- `ros2 topic echo /joint_states`
- `ros2 run tf2_tools view_frames`
- `ros2 run tf2_ros tf2_echo odom base_link`

## 9. Notes
If you plan to continue to hardware later, keep the simulation flow separate from the Pi hardware flow. This file covers only setup through simulation. For hardware-specific instructions, create a separate hardware README later.
