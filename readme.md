This guide is designed to help you set up, simulate, and eventually run your mobile robot using the **Articubot One** project framework based on the provided sources. You can use this content as a technical specification for your development environment.

# Articubot One: Step-by-Step Implementation Guide

## 1. Project Overview
The goal is to build a differential drive mobile robot using a **Raspberry Pi 4B**, **ROS 2 Humble** (recommended), and an **Arduino** for motor control. The project follows a "Simulation First" approach to verify the **URDF (3D model)** and control logic before deploying to physical hardware.

## 2. Workspace Setup
Execute these commands to prepare the environment on either your development PC (for simulation) or the Raspberry Pi (for hardware).

```bash
# Create the workspace
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src

# Clone compulsory repositories
git clone https://github.com/joshnewans/articubot_one.git
git clone https://github.com/joshnewans/diffdrive_arduino.git -b humble
git clone https://github.com/joshnewans/serial.git

# Install dependencies and build
cd ~/robot_ws
sudo apt update
sudo apt install ros-humble-ros-gz ros-humble-gz-ros2-control ignition-fortress
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## 3. Phase 1: Virtual Simulation (Gazebo)
Before connecting electronics, verify the robot's design and movement in a virtual world.

### Step 1: Launch the Simulator
```bash
ros2 launch articubot_one launch_sim.launch.py
```
*This command starts Gazebo, loads the URDF, enables ros2_control in sim, bridges `/clock`, and spawns the diff-drive + joint state controllers after the robot is created in the world.*

> Note: The current simulator launch uses `use_sim_time:=true` and a delayed spawner step to avoid controller manager startup timing issues. If controller activation still fails, run the spawners manually after the robot appears in Gazebo:
>
> ```bash
> ros2 run controller_manager spawner diff_cont
> ros2 run controller_manager spawner joint_broad
> ```

*On Raspberry Pi we run Gazebo Sim headless (no GUI) and use the built-in diff drive system plugin.*

### Step 2: Teleoperation (Control)
Open a **new terminal** and run:
```bash
source ~/robot_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```
*Note: For the Pi headless setup, publish to the mux input: `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy`.*

### Step 3: Verify Topics and Commands
Use these to confirm the node wiring and see the exact Twist commands as you press keys:
```bash
ros2 node list
ros2 topic list
ros2 topic info -v /cmd_vel
ros2 topic echo /cmd_vel
```

### Step 4: Verify Robot Pose (Odometry and TF)
To confirm the robot is actually moving and see its position/orientation:
```bash
# See if odometry and transforms are published
ros2 topic list | grep -E "odom|tf|joint_states"

# Watch odometry updates
ros2 topic echo /diff_cont/odom

# Inspect transforms
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo odom base_link
```

If `/diff_cont/odom` or `/joint_states` is missing, the ros2_control stack is not active. To publish them, run the sim with ros2_control and start the controllers:

```bash
# Launch sim with ros2_control enabled
ros2 launch articubot_one launch_sim.launch.py use_ros2_control:=true

# In a new terminal, start controllers
ros2 run controller_manager spawner diff_cont
ros2 run controller_manager spawner joint_broad
```

---

## 4. Phase 2: Hardware Preparation (Raspberry Pi 4B)
To transition to the real robot, the Raspberry Pi needs specific configurations to handle serial and camera data.

### System Configuration
1.  **Add User Groups:** Give your user permission to access hardware.
    ```bash
    sudo usermod -a -G video,dialout $USER
    ```
2.  **Disable Conflicting Services:** Remove `brltty` to prevent it from blocking the Arduino's serial connection.
    ```bash
    sudo apt remove brltty
    ```
3.  **Enable Camera (Legacy Mode):** Edit `/boot/firmware/config.txt`.
    *   Set `camera_auto_detect=0`
    *   Add `start_x=1`

---

## 5. Phase 3: Physical Hardware Launch
Once the electronics (Battery, Pi, Motor Driver, Motors) are connected.

For the full hardware bringup checklist, Arduino serial setup, launch command, verification steps, and troubleshooting, see `README_HARDWARE.md`.

### Step 1: Launch Robot Hardware
```bash
ros2 launch articubot_one launch_robot.launch.py
```
*This initiates the `diff_drive_arduino` hardware interface and the controller manager.*

### Step 2: Spawn Controllers
If they are not automatically started in the launch file, run these in a new terminal:
```bash
ros2 run controller_manager spawner diff_cont
ros2 run controller_manager spawner joint_broad
```

### Step 3: Verify and Move
Verify the hardware interfaces are active:
```bash
ros2 control list_hardware_interfaces
```
Then use the **Teleop** command from Phase 1 to move the physical robot.

## 6. Advanced Features (Optional)
*   **SLAM (Mapping):** `ros2 launch slam_toolbox online_async_launch.py params_file:=./src/articubot_one/config/mapper_params_online_async.yaml use_sim_time:=true`.
*   **Navigation:** `ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true`.
*   **Ball Tracking:** `ros2 launch articubot_one ball_tracker.launch.py sim_mode:=true`.

### Troubleshooting
*   **CMake Errors:** Ensure CMake is version 3.20 or higher. Use `sudo apt install cmake` or Kitware's repository if needed.
*   **Gazebo Classic packages missing on arm64:** Use Gazebo Sim (ros_gz) as shown above, or run Gazebo Classic on an x86_64 PC.
*   **Lag on Pi:** If Gazebo is too slow on the Pi, run the simulation on a laptop and only the `launch_robot.launch.py` on the Pi.
