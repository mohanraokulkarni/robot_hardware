# Articubot One Hardware Bringup

This file explains how to run the real robot on the Raspberry Pi with ROS 2 Humble, `ros2_control`, and an Arduino running the Josh Newans ROS Arduino Bridge firmware.

Use this after the simulation works.

For the shortest command-only startup flow, see `README_ROBOT_RUN.md`.

## 1. Hardware stack

- Raspberry Pi running Ubuntu 22.04 and ROS 2 Humble
- Arduino connected to the Pi over USB serial
- Arduino firmware from `joshnewans/ros_arduino_bridge`
- `diffdrive_arduino` ROS 2 hardware interface
- `controller_manager` with:
  - `diff_cont`
  - `joint_broad`
- `twist_mux` routing velocity commands to `/diff_cont/cmd_vel_unstamped`

The hardware launch file is:

```bash
ros2 launch articubot_one launch_robot.launch.py
```

The default Arduino serial device is `/dev/ttyUSB0`. You can override it at launch.

## 2. Install and build

From the workspace root:

```bash
cd ~/robot_ws
sudo apt update
sudo apt install -y ros-humble-ros2-control ros-humble-controller-manager ros-humble-diff-drive-controller ros-humble-joint-state-broadcaster ros-humble-twist-mux ros-humble-xacro
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

If you also use this Pi for simulation:

```bash
sudo apt install -y ros-humble-ros-gz ros-humble-gz-ros2-control ignition-fortress
```

## 3. User permissions

Give the Pi user access to serial and camera/video devices:

```bash
sudo usermod -a -G dialout,video $USER
```

Log out and log back in, or reboot:

```bash
sudo reboot
```

After reboot, confirm the active shell has the groups:

```bash
groups
```

You should see `dialout` and `video`.

Remove `brltty` if it is installed, because it can grab Arduino USB serial adapters:

```bash
sudo apt remove brltty
```

## 4. Arduino firmware

Flash the Arduino with:

```text
https://github.com/joshnewans/ros_arduino_bridge.git
```

The `diffdrive_arduino` hardware plugin expects the firmware to understand these serial commands:

- `e`: read left and right encoder counts
- `m <left> <right>`: command motor counts per control loop
- `u <p>:<d>:<i>:<o>`: optional PID update

The current robot config uses:

- Baud rate: `57600`
- Encoder counts per revolution: `3436`
- Hardware plugin: `diffdrive_arduino/DiffDriveArduinoHardware`
- Timeout parameter: `timeout_ms`

These values are configured in:

```text
src/articubot_one/description/ros2_control.xacro
```

Controller wheel geometry is configured in:

```text
src/articubot_one/config/my_controllers.yaml
```

## 5. Find the Arduino serial device

Plug in the Arduino and run:

```bash
lsusb
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
```

Common devices:

- Arduino Uno/Mega: `/dev/ttyACM0`
- USB serial adapter/Nano clone: `/dev/ttyUSB0`
- Stable by-id path: `/dev/serial/by-id/...`

Prefer `/dev/serial/by-id/...` when available because it stays stable across reboots.

## 6. Launch the real robot

First put the robot on blocks or lift the wheels off the ground.

Default serial device:

```bash
cd ~/robot_ws
source install/setup.bash
ros2 launch articubot_one launch_robot.launch.py
```

If your Arduino is on `/dev/ttyACM0`:

```bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

If you have a stable by-id path:

```bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/serial/by-id/YOUR_ARDUINO_ID
```

Expected launch signs:

- `robot_state_publisher` starts and prints robot segments
- `twist_mux` subscribes to `cmd_vel_joy`, `cmd_vel`, and `cmd_vel_tracker`
- `ros2_control_node` loads hardware `RealRobot`
- `DiffDriveArduinoHardware` configures successfully
- `spawner` starts `diff_cont` and `joint_broad`

## 7. Verify controllers

Open a new terminal:

```bash
cd ~/robot_ws
source install/setup.bash
ros2 control list_controllers
ros2 control list_hardware_interfaces
```

Expected:

- `diff_cont` is `active`
- `joint_broad` is `active`
- wheel velocity command interfaces are available
- wheel position and velocity state interfaces are available

Check topics:

```bash
ros2 topic list | grep -E 'cmd_vel|odom|joint_states|tf'
ros2 topic echo /joint_states
ros2 topic echo /diff_cont/odom
```

## 8. Move the robot

Keyboard teleop:

```bash
cd ~/robot_ws
source install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

The command flow is:

```text
/cmd_vel_joy -> twist_mux -> /diff_cont/cmd_vel_unstamped -> diff_cont -> diffdrive_arduino -> Arduino
```

To inspect commands:

```bash
ros2 topic echo /cmd_vel_joy
ros2 topic echo /diff_cont/cmd_vel_unstamped
```

## 9. Common problems

### `executable 'spawner.py' not found`

ROS 2 Humble uses `spawner`, not `spawner.py`.

The hardware launch file should contain:

```python
executable="spawner"
```

### `Failed to open Arduino serial device`

Check the device path:

```bash
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
```

Then launch with the correct path:

```bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

Also check:

```bash
groups
sudo apt remove brltty
```

If `groups` does not show `dialout`, reboot or log out and back in.

### Hardware loads but controllers do not activate

Run:

```bash
ros2 control list_controllers
ros2 control list_hardware_interfaces
```

If the controller manager is running but controllers are not active:

```bash
ros2 run controller_manager spawner diff_cont -c /controller_manager
ros2 run controller_manager spawner joint_broad -c /controller_manager
```

### No odometry or joint states

Check that the Arduino firmware responds to encoder reads and that encoder wires are connected.

Then inspect:

```bash
ros2 topic echo /joint_states
ros2 topic echo /diff_cont/odom
```

If values stay at zero while wheels move, the motor command path may work but the encoder path does not.

### Robot moves in the wrong direction

Check motor polarity and encoder sign. If one side is reversed, fix wiring or update the Arduino firmware/motor direction constants.

Do not compensate with random wheel radius or wheel separation changes. Calibrate geometry after direction and encoder signs are correct.

## 10. Useful file map

```text
src/articubot_one/launch/launch_robot.launch.py
  Hardware launch: robot_state_publisher, twist_mux, ros2_control_node, controller spawners.

src/articubot_one/launch/rsp.launch.py
  Builds robot_description from xacro.

src/articubot_one/description/robot.urdf.xacro
  Main robot xacro args, including serial_device.

src/articubot_one/description/ros2_control.xacro
  RealRobot hardware plugin, serial settings, wheel joints.

src/articubot_one/config/my_controllers.yaml
  diff_drive_controller and joint_state_broadcaster settings.

src/diffdrive_arduino/hardware/diffbot_system.cpp
  ROS 2 hardware interface for Arduino serial communication.

src/diffdrive_arduino/hardware/include/diffdrive_arduino/arduino_comms.hpp
  Low-level serial commands sent to Arduino.
```

## 11. Clean restart checklist

Use this when hardware behavior is confusing:

```bash
cd ~/robot_ws
source install/setup.bash
groups
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
colcon build --symlink-install
source install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

Use the actual serial path found on your Pi.
