Follow these steps to configure the Mobile Manipulator (MM).

# Catkin workspace
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ..
catkin_make
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
Clone the repositories
```
cd ~/catkin_ws/src/
git clone https://github.com/manuelbonilla/vito-robot.git
cd vito-robot
git checkout iliad
git submodule init
git submodule update
cd pisa-iit-soft-hand/
git submodule init
git submodule update
```

# Build
```
cd ~/catkin_ws
catkin_make
rospack profile
```

# Test
Single arm
```
roslaunch single_lwr_launch single_lwr.launch
```
Multiple arms
```
roslaunch vito_description display_iliad_mm.launch
```
Open `rqt` and try to move the robot around :robot: 