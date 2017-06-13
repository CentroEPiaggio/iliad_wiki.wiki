Welcome to the ILIAD wiki!

The software we develop is to be used on Ubuntu Xenial, with ROS Kinetic and Gazebo 8.

# Ubuntu
All the software is tested on **Ubuntu Xenial**.

# ROS and Gazebo setup
Go to [ROS Kinetic install guide](http://wiki.ros.org/kinetic/Installation/Ubuntu) and install only the core of ROS, i.e.

```
sudo apt-get install ros-kinetic-ros-base
```
Further ROS packages can be addedd manually later.

Follow [Gazebo 8 install guide](http://gazebosim.org/tutorials/?tut=ros_wrapper_versions) to install Gazebo8 alongside ROS Kinetic.

Check if launching `roscore` and `gazebo` on a terminal, the correct versions have been installed.

# catkin

```
sudo apt-get install ros-kinetic-catkin
```

# Simulation tools
```
sudo apt-get install ros-kinetic-rviz
```

