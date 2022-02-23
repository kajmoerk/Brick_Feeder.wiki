### 1. Firstly you need to install ROS2, preferably Galactic.
### 2. Then install the micro-ROS build system:
```console
# Source the ROS 2 installation
source /opt/ros/$ROS_DISTRO/setup.bash

# Create a workspace and download the micro-ROS tools
mkdir microros_ws
cd microros_ws
git clone -b $ROS_DISTRO https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup

# Update dependencies using rosdep
sudo apt update && rosdep update
rosdep install --from-path src --ignore-src -y

# Install pip
sudo apt-get install python3-pip

# Build micro-ROS tools and source them
colcon build
source install/local_setup.bash
```
### 3. Then create and build firmware for your specific microcontroller (In this case i use esp32) 
https://micro.ros.org/blog/2020/08/27/esp32/ 
```console
ros2 run micro_ros_setup create_firmware_ws.sh freertos esp32
ros2 run micro_ros_setup configure_firmware.sh int32_publisher -t udp -i [your local machine IP] -p 8888
ros2 run micro_ros_setup build_firmware.sh
```
Confirm that you now have the following filesystem: microros_ws/firmware/mcu_ws

### 4. Next, follow this guide on how to create a custom msg:
https://micro.ros.org/docs/tutorials/advanced/create_new_type/ \
You can substitute the .msg file with .srv depending on if you want to create a custom message or service. \
Extra info about messages and service can be found here:
https://docs.ros.org/en/foxy/Tutorials/Custom-ROS2-Interfaces.html 

### 5. Now we build the firmware again:
```console
ros2 run micro_ros_setup configure_firmware.sh
ros2 run micro_ros_setup configure_firmware.sh int32_publisher -t udp -i [your local machine IP] -p 8888
ros2 run micro_ros_setup build_firmware.sh
```
### 6. locate your newly build message/serive at: microros_ws/firmware/mcu_ws/install/include/<YOUR_FOLDER_NAME>
If you build a message you should have a msg folder in it. If you build a service you should have a srv folder in it.
### 7. Now copy <YOUR_FOLDER_NAME> including everything in it to your arduino or platformio micro-ros-arduino src library.

If you have not already, then you need to setup the Arduino IDE or platformIO to be able to compile the micro-ros library \
For platformtIO you can follow this guide [link](https://github.com/kajMork/Brick_Feeder/wiki/Setup-PlatformIO-with-micro-ros-arduino-(for-esp32))

I use platformio and i found my library at:
/home/<YOUR_USERNAME>/Documents/PlatformIO/Projects/micro_ros_test_dev/.pio/libdeps/nodemcu-32s/micro_ros_arduino/src

for the Arduino IDE you can find the folder at:
/home/ubu/Arduino/libraries/micro_ros_arduino-galactic/src

### 7. Now we can include the message/service in our code like this:
```c++
#include <my_custom_message/msg/my_custom_message.h>

my_custom_message__msg__MyCustomMessage msg;

msg.byte_test = 3;
msg.uint32_test = 42;
```
Extra information for troubleshooting can be found here: \
[ Cannot create a custom micro-ROS type following the tutorial. #193 ](https://github.com/micro-ROS/micro_ros_setup/issues/193) \
[Video guide for setup of custom msg.](https://asciinema.org/a/ERulP9hCXpkzPgpS0eKXPcozz) \
[ Custom messages/services generation #14 ](https://github.com/micro-ROS/micro_ros_arduino/issues/14)

sudo docker run --rm -v $(pwd):/project --env MICROROS_LIBRARY_FOLDER=extras microros/micro_ros_static_library_builder:latest -p eps32


