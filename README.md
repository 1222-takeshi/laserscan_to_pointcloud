# laser_to_pointcloud
This package is ROS 2 package.

This package can convert /scan (sensor_msgs::msg::LaserScan) to /pointcloud (sensor_msgs::msg::PointCloud2) .

Note: The point coordinates are computed directly from the scan ranges and angles in the scanner's own coordinate frame and are published with `frame_id` set to `base_link`. No TF transformation is applied.

## Performed environment
Ubuntu 22.04 / ROS 2 Humble

## Dependencies
The dependencies declared in `package.xml` are:

- `ament_cmake_auto` (build tool)
- `ament_cmake` (build only)
- `libpcl-all-dev`
- `pcl_conversions`
- `pcl_msgs`
- `pcl_ros`
- `rclcpp`
- `sensor_msgs`
- `ament_lint_auto` (test only)

`libpcl-all-dev` is a rosdep key, not an apt package name. On Ubuntu, rosdep installs it as `libpcl-dev`.

## Build
The repository is named `laserscan_to_pointcloud`; the package inside it is
`laser_to_pointcloud`. Clone it into the `src` directory of a ROS 2 workspace,
install the dependencies, and build from the workspace root.

These steps assume that ROS 2 Humble is installed under `/opt/ros/humble`, together with
the development tools from the official install guide (`sudo apt install ros-dev-tools`).
If `rosdep` has not been set up on this machine yet, run `sudo rosdep init` and
`rosdep update` once before `rosdep install`.

``` sh
source /opt/ros/humble/setup.bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/1222-takeshi/laserscan_to_pointcloud.git
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -y
colcon build --packages-select laser_to_pointcloud
source install/setup.bash
```

`colcon build` builds the tests by default, which needs `ament_lint_auto`. To
build without them, add `--cmake-args -DBUILD_TESTING=OFF`.

## How to Run
``` sh
ros2 launch laser_to_pointcloud laser_to_pointcloud_launch.xml
```

The launch file takes two arguments:

| Argument | Default |
|---|---|
| `input_scan_topic` | `/scan` |
| `output_pointcloud_topic` | `/pointcloud` |

For example:

``` sh
ros2 launch laser_to_pointcloud laser_to_pointcloud_launch.xml input_scan_topic:=/front/scan
```
