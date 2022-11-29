
While in ROS 1 `catkin` was used, in ROS 2 the build system `colcon` is used.

## A Simple talker and listener

### Create the workspace

```
$ mkdir -p my_project/src
$ cd my_project
$ colcon build --symlink-install
```

This creates an empty workspace and uses Symlinks instead of copies. With Symlinks we do not have to rebuild the whole workspace later on when changing some files.


### Create a new package

```
$ cd src
$ ros2 pkg create --license MIT --build-type ament_cmake demo_package
```

Inside of the Workspace `my_project` we change into the `src` folder and create an empty package which uses `cmake` with the `ament` macros.
All CPP files should be placed inside `demo_package/src` and `demo_package/include/demo_package`


### Launch files

```
$ cd demo_package
$ mkdir launch
$ nano CMakeLists.txt
```

In the `CMakeLists.txt` just above the `ament_package()` the following has to be added to include the launch files in the installation process:
```
install(
  DIRECTORY launch
  DESTINATION share/${PROJECT_NAME}
)
```

Launch files look like this (talker as cpp and listener as python):
```
$ nano talker.launch.cpp
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='demo_nodes_cpp',
            executable='talker'
        )
    ])
```

```
$ nano listener.launch.cpp
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='demo_nodes_py',
            executable='listener'
        )
    ])
```

### External packages

If the package depends on other external packages, these have to be added into the `package.xml` which is used in ROS 2 and catkin.

Add for example these lines to depend on the `demo_nodes_cpp` and `demo_nodes_py`packages:

```
<exec_depend>demo_nodes_cpp</exec_depend>
<exec_depend>demo_nodes_py</exec_depend>
```


### Build the package

Finally change to the main workspace directory again (`my_project`) and build the workspace as done when it was initialized:

```
$ cd ../..
$ colcon build --symlink-install
```

### Testing the workspace

This step can be done in different terminals or on different hardware nodes. First the environment hast to be loaded/sourced, after ROS can be started:

```
$ source install/setup.bash
$ ros2 launch demo_package talker.launch.py
```
```
$ source install/setup.bash
$ ros2 launch demo_package listener.launch.py
```


## ROS2 with URDF and Gazebo

This example is based on the previous one with a robot defined in URDF and one launch file to start everything.

### Create a demo robot

#### Define the robot

In the `demo_package` create a directory `description` and add the urdf/xacro files in there. In this example a base plate with a slider on top will be published:

```
$ mkdir descriptions
$ nano descriptions/demo_robot.urdf.xacro

<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro"  name="demo_robot">

    <!-- Macros to make it easier to draw boxes and cylinders -->
    <xacro:macro name="inertial_box" params="mass x y z *origin">
        <inertial>
            <xacro:insert_block name="origin"/>
            <mass value="${mass}" />
            <inertia ixx="${(1/12) * mass * (y*y+z*z)}" ixy="0.0" ixz="0.0"
                     iyy="${(1/12) * mass * (x*x+z*z)}" iyz="0.0"
                     izz="${(1/12) * mass * (x*x+y*y)}" />
        </inertial>
    </xacro:macro>
    <xacro:macro name="inertial_cylinder" params="mass length radius *origin">
        <inertial>
            <xacro:insert_block name="origin"/>
            <mass value="${mass}" />
            <inertia ixx="${(1/12) * mass * (3*radius*radius + length*length)}" ixy="0.0" ixz="0.0"
                     iyy="${(1/12) * mass * (3*radius*radius + length*length)}" iyz="0.0"
                     izz="${(1/2) * mass * (radius*radius)}" />
        </inertial>
    </xacro:macro>

    <!-- Materials -->
    <material name="green">
        <color rgba="0.2 1 0.2 1"/>
    </material>
    <material name="blue">
        <color rgba="0.2 0.2 1 1"/>
    </material>

    <link name="world"></link>

    <!-- A slider -->
    <joint name="slider_joint" type="prismatic">
        <origin xyz="-1.25 0 0.1" rpy="0 0 0"/>
        <parent link="world"/>
        <child link="slider_link"/>
        <axis xyz="1 0 0"/>
        <limit lower="0" upper="2" velocity="100" effort="100"/> 
    </joint>

    <link name="slider_link">
        <visual>
            <origin xyz="0 0 0.075" rpy="0 0 0"/>
            <geometry>
                <box size="0.5 0.25 0.15" />
            </geometry>
            <material name="blue" />
        </visual>
        <collision>
            <origin xyz="0 0 0.075" rpy="0 0 0"/>
            <geometry>
                <box size="0.5 0.25 0.15" />
            </geometry>
        </collision>
        <xacro:inertial_box mass="0.5" x="0.5" y="0.25" z="0.15">
            <origin xyz="0 0 0.075" rpy="0 0 0"/>
        </xacro:inertial_box>
    </link>

    <!-- An arm connectrd to the slider -->
    <joint name="arm_joint" type="revolute">
        <origin xyz="0.25 0 0.15" rpy="0 0 0"/>
        <parent link="slider_link"/>
        <child link="arm_link"/>
        <axis xyz="0 -1 0"/>
        <limit lower="0" upper="${pi/2}" velocity="100" effort="100"/>
        <dynamics damping="10.0" friction="10.0"/>
    </joint>

    <xacro:property name="arm_length" value="1" />
    <xacro:property name="arm_radius" value="0.1" />
    <link name="arm_link">
        <visual>
            <origin xyz="${arm_length/2} 0 0" rpy="0 ${pi/2} 0"/>
            <geometry>
                <cylinder length="${arm_length}" radius="${arm_radius}" />
            </geometry>
            <material name="orange" />
        </visual>
        <collision>
            <origin xyz="${arm_length/2} 0 0" rpy="0 ${pi/2} 0"/>
            <geometry>
                <cylinder length="${arm_length}" radius="${arm_radius}" />
            </geometry>
        </collision>
        <xacro:inertial_cylinder mass="1.0" length="${arm_length}" radius="${arm_radius}">
            <origin xyz="${arm_length/2} 0 0" rpy="0 ${pi/2} 0"/>
        </xacro:inertial_cylinder>
    </link>


    <!-- Gazebo specific mappings and definitions -->
    <gazebo reference="slider_link">
        <material>Gazebo/Green</material>
    </gazebo>
    <gazebo reference="arm_link">
        <material>Gazebo/Blue</material>
    </gazebo>

    <gazebo>
        <plugin name="gazebo_ros_joint_state_publisher"
            filename="libgazebo_ros_joint_state_publisher.so">
            <update_rate>20</update_rate>
            <joint_name>slider_joint</joint_name>
            <joint_name>arm_joint</joint_name>
        </plugin>
    </gazebo>

</robot>
```

#### Install the robots

To use the robots after installation, they have to be added to the `CMakeLists.txt` file the same way as the launch files previously:

```
install(
  DIRECTORY launch description
  DESTINATION share/${PROJECT_NAME}
)
```


#### Create a Launch-File

To start everything up, the node including gazebo, a launch file like the following can be created:

```
$ nano simulation.launch.py

import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource

from launch_ros.actions import Node
import xacro

def generate_launch_description():
    pkg_name = 'demo_package'
    file_subpath = 'description/demo_robot.urdf.xacro'

    xacro_file = os.path.join(get_package_share_directory(pkg_name),file_subpath)
    robot_description_raw = xacro.process_file(xacro_file).toxml()

    node_robot_state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        output='screen',
        parameters=[{
            'robot_description': robot_description_raw,
            'use_sim_time': True}]
    )

    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([os.path.join(
            get_package_share_directory('gazebo_ros'), 'launch'), '/gazebo.launch.py']),
        )

    spawn_entity = Node(package='gazebo_ros', executable='spawn_entity.py',
                    arguments=['-topic', 'robot_description',
                               '-entity', 'my_robot'],
                    output='screen')

    return LaunchDescription([
        gazebo,
        node_robot_state_publisher,
        spawn_entity
    ])
```







