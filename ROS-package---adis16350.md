# ROS package info

Package contains: reading IMU data from USB, calculating acceleration, angular velocity and orientation (using complementary filter), publishing sensor_msgs/Imu message on topic, services for settings registers Adis16350, diagnostics, URDF model and visualization.

# Launch
with visualization - using for debug.

    roslaunch adis16350 display.launch

without visualization. For implentation on robotics system should be include this file in robots launch file.

    roslaunch adis16350 adis_driver.launch

# Nodes
## adis16350_node

### Published topics

### Services

### Parameters

### Diagnostics

## adis16350_broadcaster

### Subscribed topics

### Published topics

### Services


