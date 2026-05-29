# Quick Robot Run Commands

Use this file when the robot hardware is already assembled and you want to start it quickly.

## 1. Open terminal 1: prepare workspace

```bash
cd ~/robot_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
```

## 2. Check user permissions

```bash
groups
```

You should see:

```text
dialout video
```

If not, run this once, then reboot:

```bash
sudo usermod -a -G dialout,video $USER
sudo reboot
```

## 3. Connect Arduino and find serial port

Plug in the Arduino USB cable, then run:

```bash
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
```

Common choices:

```text
/dev/ttyACM0
/dev/ttyUSB0
/dev/serial/by-id/...
```

Prefer `/dev/serial/by-id/...` if it appears.

## 4. Build before launch

```bash
cd ~/robot_ws
colcon build --symlink-install
source install/setup.bash
```

## 5. Launch robot hardware

Open terminal 1 and run the hardware launch.

If Arduino is `/dev/ttyUSB0`:

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyUSB0
```

If Arduino is `/dev/ttyACM0`:

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

If using `/dev/serial/by-id/...`:

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/serial/by-id/YOUR_ARDUINO_ID
```

Leave this terminal running.

## 6. Open terminal 2: verify controllers

```bash
cd ~/robot_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 control list_controllers
ros2 control list_hardware_interfaces
```

Expected:

```text
diff_cont active
joint_broad active
```

## 7. Check robot topics

```bash
ros2 topic list | grep -E 'cmd_vel|odom|joint_states|tf'
ros2 topic echo /joint_states
```

To check odometry:

```bash
ros2 topic echo /diff_cont/odom
```

## 8. Open terminal 3: drive with keyboard

Keep the robot wheels lifted first.

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

Command path:

```text
keyboard -> /cmd_vel_joy -> twist_mux -> /diff_cont/cmd_vel_unstamped -> Arduino
```

## 9. Stop robot

In the keyboard teleop terminal:

```text
press k or space to stop
press Ctrl+C to exit
```

Then stop the launch terminal:

```text
Ctrl+C
```

## 10. Rerun after robot power off

If the robot was turned off, do this clean restart.

### Terminal 1: start robot hardware again

Power on the robot and plug in the Arduino USB cable. Then check the port:

```bash
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
```

Launch with the port you see.

For `/dev/ttyUSB0`:

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyUSB0
```

For `/dev/ttyACM0`:

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

Leave terminal 1 running.

### Terminal 2: start keyboard control again

```bash
cd ~/robot_ws
source ~/robot_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

This is the normal two-terminal setup:

```text
terminal 1: ros2 launch articubot_one launch_robot.launch.py serial_device:=...
terminal 2: ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
```

## 11. If launch fails

### Serial device error

Run:

```bash
ls -l /dev/ttyACM* /dev/ttyUSB* /dev/serial/by-id/* 2>/dev/null
groups
```

Then relaunch with the correct device:

```bash
ros2 launch articubot_one launch_robot.launch.py serial_device:=/dev/ttyACM0
```

### Controllers not active

Run:

```bash
ros2 run controller_manager spawner diff_cont -c /controller_manager
ros2 run controller_manager spawner joint_broad -c /controller_manager
ros2 control list_controllers
```

### Arduino serial blocked

Run:

```bash
sudo apt remove brltty
sudo reboot
```

## 12. Full hardware details

For deeper setup and troubleshooting, read:

```text
README_HARDWARE.md
```
