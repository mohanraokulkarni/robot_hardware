# Articubot One Quick Start

This quick setup file gets the workspace built and the Gazebo simulation running as fast as possible.

## 1. Prepare the workspace
```bash
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src
```

## 2. Clone packages
```bash
git clone https://github.com/joshnewans/articubot_one.git
git clone https://github.com/joshnewans/diffdrive_arduino.git -b humble
git clone https://github.com/joshnewans/serial.git
```

## 3. Install dependencies
```bash
sudo apt update
sudo apt install -y ros-humble-desktop ros-humble-ros-gz ros-humble-ros-gz-bridge ros-humble-gz-ros2-control ros-humble-controller-manager ros-humble-diff-drive-controller ros-humble-joint-state-broadcaster ros-humble-robot-state-publisher ros-humble-joint-state-publisher ros-humble-twist-mux ros-humble-joy ros-humble-teleop-twist-joy ros-humble-xacro
```

## 4. Build the workspace
```bash
cd ~/robot_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## 5. Start simulation
```bash
ros2 launch articubot_one launch_sim.launch.py
```

## 6. Control the robot
Open a new terminal and run:
```bash
source ~/robot_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

## 7. If controllers do not become active
```bash
ros2 run controller_manager spawner diff_cont
ros2 run controller_manager spawner joint_broad
```

## 8. Verify basic topics
```bash
ros2 topic list | grep -E 'clock|cmd_vel|odom|joint_states'
ros2 topic echo /clock
ros2 topic echo /cmd_vel_joy
ros2 topic echo /diff_cont/odom
ros2 topic echo /joint_states
```

For the full technical setup and simulator details, see `README_SIMULATION.md`.
