This page describes how to run the DMIE_AGV simulation and use it to map and localise.

See Installation Prerequisites page first and then follow the below instructions

1. Start ROS Master
```
roscore
```
2. Launch Warehouse Environment
```
roslaunch dmie_agv_main warehouse.launch
```
3. Spawn DMIE_AGV Robot Model
```
roslaunch dmie_agv_main spawn_agv.launch
```
4. Launch Teleop
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```
