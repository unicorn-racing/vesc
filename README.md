# vesc — UNICORN Racing fork

Branch **`unicorn`** = upstream [f1tenth/vesc](https://github.com/f1tenth/vesc) `ros2` (153998d, 2023-03-27, the
Humble fix) plus the changes we run on our cars (BSD-3 license kept). Builds on ROS 2 **Jazzy and Humble** (CI); the
serial transport (`serial_driver`, `io_context`) comes from apt through rosdep.

| Change | Why |
|---|---|
| VESC IMU on its own 100 Hz timer, topic names without overlap; frames `vesc_imu` | a steady IMU rate, no name clash with the car's main IMU |
| `ackermann_to_vesc` and `vesc_to_odom` apply new gains and offsets at runtime (`ros2 param set`, or a calibration node's apply), by @freshleesh | retune `speed_to_erpm_gain` / servo gain and offset per car without restarting |
| `vesc_to_odom`: speed sign; launch files take the car's parameters from a `vesc_config` file | per-car values in one file instead of the launch files |
| macOS build fix | a Mac mini ran the car in 2026-06 |

History: the team's commits from `sensor/vesc` of
[HMCL-UNIST/unicorn-racing-stack](https://github.com/HMCL-UNIST/unicorn-racing-stack), re-applied on the upstream commit.

---

# Veddar VESC Interface

![ROS2 CI Workflow](https://github.com/f1tenth/vesc/workflows/ROS2%20CI%20Workflow/badge.svg)

Packages to interface with Veddar VESC motor controllers. See https://vesc-project.com/ for details

This is a ROS2 implementation of the ROS1 driver using the new serial driver located in [transport drivers](https://github.com/ros-drivers/transport_drivers).

## How to test

1. Clone this repository and [transport drivers](https://github.com/ros-drivers/transport_drivers) into `src`.
2. `rosdep update && rosdep install --from-paths src -i -y`
3. Plug in the VESC with a USB cable.
4. Modify `vesc/vesc_driver/params/vesc_config.yaml` to reflect any changes.
5. Build the packages `colcon build`
6. `ros2 launch vesc_driver vesc_driver_node.launch.py`
7. If prompted "permission denied" on the serial port: `sudo chmod 777 /dev/ttyACM0`
