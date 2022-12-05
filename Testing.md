## ROS 2 with Gazebo

The documentation provided on [Gazebo - Docs: ROS2 Integration](https://gazebosim.org/docs/garden/ros2_integration) does not directly work due to there is no binary named `gz` but as seen on an other page, `ign gazebo sim` can be used alternatively.

1. Run the ROS 2 Gazebo bridge _ros_gz_bridge_:
```
$ ros2 run ros_gz_bridge parameter_bridge /keyboard/keypress@std_msgs/msg/Int32@gz.msgs.Int32
```

2. Run Gazebo with an empty workspace:
```
$ ign gazebo sim empty.sdf
```

3. Run a ROS 2 Topic-Listener:
```
$ ros2 topic echo /keyboard/keypress
```

4. Add the _Key Publisher_ Plugin in Gazebo:
  4.1. In the Menu on top right
  4.2. Search for _Key Publisher_
  4.3. Add the _Key Publisher_ Plugin by clicking onto it

5. Check the Bridge
  5.1. Press some keys in the Gazebo-Workspace
  5.2. Check for data in the ROS 2 Topic-Listener terminal

More tests can be found in the [Bridge communication between ROS and Gazebo](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md) readme.


## Testing a Robot in Gazebo with ROS 2

Based on https://articulatedrobotics.xyz/ready-for-ros-8-gazebo/

Starting ROS 2 with with an UDF (based on xacro): `ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$( xacro demo_robot.urdf.xacro )" -p use_sim_time:=True`.

Second starting RVIZ 2 to see what happens in ROS 2 and the defined robot: `rviz2`. Set the _Fixed Frame_ to _World_. Add a *TF* and check the _Show Names_. Finally add a *Robot Model* and set the parameter _Description Topic_ to _/robot_description_.

For testing without Gazebo, use `ros2 run joint_state_publisher_gui joint_state_publisher_gui` to move the joints.

Next start up Gazebo: `ros2 launch gazebo_ros gazebo.launch.py`

Finally add the Robot-Model from the ROS 2 topic /robot_description to the gazebo world: `ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity my_robot`.

#### Simulation Time

The Parameter `use_sim_time:=True` defines that Gazebo is the source clock. See [ROS 2 - Clock and Time :: ROS Time](http://design.ros2.org/articles/clock_and_time.html#ros-time). This Start-Parameter has to be set on all nodes!

It can be checked via `ros2 topic echo /clock`. When running Gazebo, the Simulation can be paused what is then visible in the console.


## EEROS with ROS 2

All the examples are built in `install-x86`. To run an example, change into the install directory and use `lib` as a library path:
```
$ cd install_x86
$ LD_LIBRARY_PATH="./lib/:$LD_LIBRARY_PATH" examples/...
```

### Example: HelloWorld

There is a `helloworld` [example given in EEROS](https://wiki.eeros.org/getting_started/write_app/use_on_host) which should be tried after the installation. This is not working as expected due to two problems:

1. EEROS is not in the include- nor in the library path
  * Use `link_directories(${EEROS_LIB_DIR})`
  * Use `include_directories(${EEROS_INCLUDE_DIR})`
2. The Library libucl is needed but nowhere mentioned
  * First install libucl: `sudo apt install libucl1 libucl-dev`
  * Link libucl: `target_link_libraries(helloworld PROVATE eeros ucl)`

After these changes, the hello world project should compile and be runnable:
```
$ mkdir ../build-x86/hello
$ cd ../build-x86/hello
$ cmake -DCMAKE_INSTALL_PREFIX=../../install-x86 ../../hello
$ make
$ ./helloworld
....  I:  Hello, EEROS
```

### Example: rosTest1

This Example can be used to check the connection between ROS and EEROS.

```
$ cd install_x86
$ LD_LIBRARY_PATH="./lib/:$LD_LIBRARY_PATH" examples/ros/rosTest1
```

In a second shell, use the following command to list all ROS nodes:
```
$ ros2 node list
/eerosNode
```

With the following command the topics can be listen:
```
$ ros2 topic list
/parameter_events
/rosNodeTalker/val
/rosNodeTalker/vector
/rosout
/test/safetyLevel
/test/val
/test/vector
```

The three topics under `/test/...` are the relevant ones which may be visualized:

```
$ ros2 topic echo /test/val
$ ros2 topic echo /test/vector
```



