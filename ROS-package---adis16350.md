# ROS package info

Package contains: reading IMU data from USB, calculating acceleration, angular velocity and orientation (using complementary filter), publishing sensor_msgs/Imu message on topic, services for settings registers Adis16350, diagnostics, URDF model and visualization.

# Launch
With visualization - using for debug.

    roslaunch adis16350 display.launch

Without visualization. For implentation on robotics system should be include this file in robots launch file.

    roslaunch adis16350 adis_driver.launch

# Nodes

## adis16350_node

ROS driver node for communication with Arduino. Source code: [adis16350_node.cpp](https://github.com/MichalDobis/adis16350/blob/master/src/adis16350_node.cpp)

### Published topics
/imu/data ([sensor_msgs/Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html)) - publishing meassured and filtered IMU data - linear acceleration, angular velocity and orientation
### Services

### Parameters

### Diagnostics

## adis16350_broadcaster

Optional node for visualization and debug. Node publish rotation via tf, then RVIZ can display rotation on URDF model.

### Subscribed topics
/imu/data ([sensor_msgs/Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html)) - data from IMU
### Published topics

### Services


