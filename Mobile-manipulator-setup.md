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
git checkout vito_clean
cd ..
git clone https://github.com/manuelbonilla/kuka-lwr.git
cd kuka-lwr
git checkout mb_test
cd ..
git clone https://github.com/manuelbonilla/pisa-iit-soft-hand.git
cd pisa-iit-soft-hand
git checkout mb_test
git submodule init
git submodule update
cd hand-tools/qbAPI/src
make
cd ../../qbadmin/src
make
```

# Build
```
cd ~/catkin_ws
catkin_make
```

# Test
```
roslaunch single_lwr_launch single_lwr.launch
```
Open `rqt` and try to move the robot around :robot: 