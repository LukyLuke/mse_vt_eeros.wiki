
While in ROS 1 `catkin` was used, in ROS 2 the build system `colcon` is used.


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
install(DIRECTORY launch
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

