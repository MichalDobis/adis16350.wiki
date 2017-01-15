# ROS API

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
*/imu_data ([sensor_msgs/Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html))* - publishing meassured and filtered IMU data - linear acceleration, angular velocity and orientation
### Services

*/read ([adis16350/Read](https://github.com/MichalDobis/adis16350/blob/master/srv/Read.srv))* - reading data from register. Example: *rosservice call /adis16350/read 0x36*
<br> See: [USART communication protocol](https://github.com/MichalDobis/adis16350/wiki/Arduino-source-code).<br>

*/write ([adis16350/Write](https://github.com/MichalDobis/adis16350/blob/master/srv/Write.srv))* - writing data to register. Example: *rosservice call /adis16350/write 0x36 0x0001*
<br> See: [USART communication protocol](https://github.com/MichalDobis/adis16350/wiki/Arduino-source-code) <br>

*/auto_calibrate ([std_srvs/Trigger](http://docs.ros.org/kinetic/api/std_srvs/html/srv/Trigger.html))* - start the short calibration of bias - X,Y,Z axes. <br>

*/calibrate ([std_srvs/Trigger](http://docs.ros.org/kinetic/api/std_srvs/html/srv/Trigger.html))* - start longer calibration of bias (cca 30 seconds). You shouldn't move with Adis. When calibration is in process Adis can't publish data.

*/z_gyro_calibration ([std_srvs/Trigger](http://docs.ros.org/kinetic/api/std_srvs/html/srv/Trigger.html))* - start manual calibration of bias (cca 30 seconds) only Z axe. This calibration is most precise. Node computes bias and then is writing on Z_GYRO_OFF register. You shouldn't move with Adis. When calibration is in process Adis can't publish data. <br>

*/init ([std_srvs/Trigger](http://docs.ros.org/kinetic/api/std_srvs/html/srv/Trigger.html))* - Initialize port and Adis control registers, when is parameter enable_write_to_registers = true

*/diagnostics [diagnostic_msgs/DiagnosticArray](http://docs.ros.org/api/diagnostic_msgs/html/msg/DiagnosticArray.html))* - publishing status information and errors <br><br>

NOTES: Launch file used a namespace adis16350, then names of services and topics are /adis16350/name
### Parameters

All parameters you can find in [adis_parameters.yaml](https://github.com/MichalDobis/adis16350/blob/master/config/adis_parameters.yaml).


## adis16350_broadcaster

Optional node for visualization and debug. Node publish rotation via tf, then RVIZ can display rotation on URDF model.

### Subscribed topics
*/imu/data ([sensor_msgs/Imu](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html))* - data from IMU.
### Published topics

*/tf ([tf/tfMessage](http://docs.ros.org/jade/api/tf/html/msg/tfMessage.html))* - node is broadcasting tf.


