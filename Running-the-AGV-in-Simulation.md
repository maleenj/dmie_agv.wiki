This page describes how to run the DMIE_AGV simulation and use it to map and localise.

See [Installation Prerequisites](https://github.com/maleenj/dmie_agv/wiki#install-prerequisites) page first and then follow the below instructions

## Launching The Simulation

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
## Mapping

5. Launch Gmapping

```
roslaunch dmie_agv_main gmapping_agv.launch
```

Use teleop to map environment

6. Save Map

```
rosrun map_server map_saver -f NAMEOFMAP
```

This will generate two files (NAMEOFMAP.pgm and NAMEOFMAP.yaml). 

Copy and paste the map files into the folder /dmie_agv/dmie_agv_main/maps/

## Localisation

7. Close all running nodes using ctrl + c. Then Repeat steps 1 to 4 to launch the simulation again.

8. Tell AMCL the location of your map. Open the file: /dmie_agv/dmie_agv_main/launch/amcl_agv.launch
   
Change Line 08
```
<arg name="map_file" default="~/catkin_ws/src/dmie_agv_main/maps/NAMEOFMAP.yaml"/>
```

9. Launch AMCL

```
roslaunch dmie_agv_main amcl_agv.launch
```

This will launch RVIZ to visualise the localisation in action. You can use teleop to drive the robot. 


