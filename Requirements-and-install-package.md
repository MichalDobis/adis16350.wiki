##Requirements
* Arduino Nano or other Arduino platform
* Arduino IDE - [download here] (https://www.arduino.cc/en/Main/Software)
* ROS Indigo

##Install Arduino
In Arduino IDE you must select your board (**tools -> board**) and upload source code on Arduino (Click on arrow).

##Install ROS package

Clone in your workspace and make:

    cd ~/catkin_ws/src
    git clone https://github.com/MichalDobis/adis16350
    cd ..
    catkin_make

On the next page will be described how to launch and configure the package.
<br>
Next page: [ROS API documentation](https://github.com/MichalDobis/adis16350/wiki/ROS-API)