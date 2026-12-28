# laser_to_pointcloud
This package is ROS 2 package.

This package can convert /scan (sensor_msgs::msg::LaserScan) to /pointcloud (sensor_msgs::msg::PointCloud2) .

Note: The point coordinates are computed directly from the scan ranges and angles in the scanner's own coordinate frame and are published with `frame_id` set to `base_link`. No TF transformation is applied.

## Performed environment
Ubuntu 22.04 / ROS 2 Humble

## How to Run
``` sh
ros2 launch laser_to_pointcloud laser_to_pointcloud_launch.xml
```
