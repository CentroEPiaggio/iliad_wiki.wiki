Welcome to the ILIAD wiki!

The software we develop is to be used on Ubuntu Xenial, with ROS Kinetic and Gazebo 8.

# Ubuntu
All the software is tested on **Ubuntu Xenial**.

# ROS and Gazebo 8 (Short version)
If the following commands do not work, try the Long version instead
```
sudo apt-get remove ros-kinetic-desktop-full
sudo apt-get remove ros-kinetic-gazebo*
sudo apt-get upgrade
sudo apt-get install ros-kinetic-gazebo8*
sudo apt-get install ros-kinetic-gazebo-worlds-oru
sudo apt-get install ros-kinetic-orunav-mpc
sudo apt-get install ros-kinetic-navigation-oru
source /opt/ros/kinetic/setup.bash
```
# ROS and Gazebo setup (Long version)
Go to [ROS Kinetic install guide](http://wiki.ros.org/kinetic/Installation/Ubuntu) and install only the core of ROS, i.e.

```
sudo apt-get install ros-kinetic-ros-base
```
Further ROS packages can be addedd manually later.

Follow [Gazebo 8 install guide](http://gazebosim.org/tutorials/?tut=ros_wrapper_versions) to install Gazebo8 alongside ROS Kinetic.


Check if launching `roscore` and `gazebo` on a terminal, the correct versions have been installed.

## catkin

```
sudo apt-get install ros-kinetic-catkin
```

## Simulation tools
```
sudo apt-get install rviz
```
## ROS packages

```
sudo apt-get install ros-kinetic-controller-manager ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller ros-kinetic-rqt ros-kinetic-rqt-controller-manager ros-kinetic-rqt-joint-trajectory-controller ros-kinetic-ros-control ros-kinetic-rqt-gui 
```
If it asks for qt5 packages, try installing qt5 from here [Qt5](https://wiki.qt.io/Install_Qt_5_on_Ubuntu)

```
sudo apt-get install ros-kinetic-rqt-plot ros-kinetic-rqt-graph ros-kinetic-rqt-rviz ros-kinetic-rqt-tf-tree 
```

## Other dependencies
```
sudo apt-get install ros-kinetic-gazebo8-ros ros-kinetic-kdl-conversions ros-kinetic-kdl-parser ros-kinetic-forward-command-controller ros-kinetic-tf-conversions ros-kinetic-xacro ros-kinetic-joint-state-publisher ros-kinetic-robot-state-publisher 
```

