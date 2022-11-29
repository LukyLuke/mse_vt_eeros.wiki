# Environment Setup

The following setup is needed in the end:
1. [ROS](https://www.ros.org/)
2. [EEROS](https://eeros.org/)
3. [Gazebo](https://gazebosim.org/home)

## Obstacles

### No Ubuntu

All tutorials and howtos from **ROS** including the whole installation process depends hardly on Ubuntu, RHEL or Windows. As I am working primary on ARCH I installed the newest ROS-Release *(humble)* on via [AUR ros2-humble](https://aur.archlinux.org/packages/ros2-humble).

This is working quite well as soon as it comes to install **EEROS**: `find_package(ROS)` throws an error which cannot be easily solved.

### ROS 1 - Noetic

There is no ROS noetic repository available for newer versions of Ubuntu: http://packages.ros.org/ros/ubuntu/dists/
The latest one is *focal* which is **Ubuntu 20.04 LTS**. This Release is EOL in 2025 and Security-Updates up to 2030.

*ROS 1 Noetic* is at the moment the latest LTS release from ROS with EOL of 2025.

### Ubuntu 22.04 LTS

In Ubuntu 22.04 LTS everything works as written in the [ROS2-Installation wiki](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).
With the newest *ROS 2* version *(humble)*, it is not possible to install EEROS directly due to the same error as in ARCH: `find_package(ROS)` throws an error which cannot be easily solved.

There are packages in the [Upstream](https://wiki.ros.org/UpstreamPackages) which may be dangerous due to mixing up ROS 1 and ROS 2 packages.
Therefore EEROS should be used with ROS 2.

#### Install ROS 2 Humble

* Follow the installation [ROS2-Installation wiki](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)
* Additionally install Joint-State Publisher GUI: `sudo apt install ros-humble-joint-state-publisher-gui`
* Additionally install Gazebo: `sudo apt install ros-humble-gazebo-ros-pkgs`
* Additionally install colcon: `sudo apt install python3-colcon-common-extensions`


#### EEROS with ROS 2

First [installing ROS 2](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) based on the main installation guide. instead of the package `ros-humble-desktop` the package `ros-humble-desktop-full` is used which is the most complete meta-package. It [includes](https://ros.org/reps/rep-2001.html#desktop-full) the desktop package and the simulation which contains gazebo.

To install EEROS, follow the [Installation Steps](https://wiki.eeros.org/getting_started/compile_eeros_host) to compile EEROS on the host. The following config.sh.in options should be used:

```
use_simulator=true
use_comedi=false
use_ros=true

ros_setup_script=/opt/ros/humble/setup.bash
```

After the repositories should be cloned with the command `./clone.sh` and built by running `./make.sh`.

This gives the following error:
```
ros2$ ./make.sh
...
-- ROS
-- **********************************
-- ROS_ROOT: 
CMake Error at CMakeLists.txt:321 (message):
  ERROR: ROS should be used but could not be found.  ROS may be not installed
  or setup.bash (for ROS) was not executed.
...
```
Followed by some more which we will take care of later.

As the error states, `ROS_HOME` seems not to be set, which can be proven:
```
ros2$ printenv | grep ROS
ROS_VERSION=2
ROS_PYTHON_VERSION=3
ROS_LOCALHOST_ONLY=0
ROS_DISTRO=humble
```

Comparing to a ROS 1 installation:
```
ros1$ printenv | grep ROS
ROS_VERSION=1
ROS_PYTHON_VERSION=3
ROS_PACKAGE_PATH=/opt/ros/noetic/share
ROSLISP_PACKAGE_DIRECTORIES=
ROS_ETC_DIR=/opt/ros/noetic/etc/ros
ROS_MASTER_URI=http://localhost:11311
ROS_ROOT=/opt/ros/noetic/share/ros
ROS_DISTRO=noetic
```

There are mainly three environment variables missing: **ROS_PACKAGE_PATH**, **ROS_ETC_DIR** and **ROS_ROOT**. These directories do no longer exist under `/opt/ros/humble/share` and therefore cannot be just be set.

First let's see if these are needed and check for the error `CMake Error at CMakeLists.txt:321` first.
```
ros2$ head -n 322 eeros/CMakeLists.txt | tail -n 3
if (NOT roslib_FOUND AND USE_ROS)
  message( FATAL_ERROR "ERROR: ROS should be used but could not be fogz sim empty.sdfund. ROS may be not installed or setup.bash (for ROS) was not executed.")
endif (NOT roslib_FOUND AND USE_ROS)
```
This error occurs because `roslib` was not found. The `roslib` is searched for on line 305 by `find_package( roslib QUIET )`. To solve this, `libroslib-dev` has to be installed. After this `/usr/lib/x86_64-linux-gnu/cmake/roslib/roslibConfig.cmake` is around and `find_package( roslib )` should work.

Running `./make.sh` again, results in a next error:
```
ros2$ ./make.sh
...
-- ROS
-- **********************************
-- ROS_ROOT: 
-- --> ROS will be used
CMake Error at CMakeLists.txt:310 (include_directories):
  include_directories given empty-string as include directory.
```

Checking the CMakeLists.txt file again for this lines:
```
ros2$ head -n 312 eeros/CMakeLists.txt | tail -n 5
  message( STATUS "--> ROS will be used")
#    set( ROS_FOUND true)
  include_directories( "${roslib_INCLUDE_DIRS}" )
  list(APPEND ROS_LIBRARIES "${roslib_LIBRARIES}")
  find_package( rosconsole QUIET)
```
The `libroslib-dev` from Ubuntu(Debian) for *ROS 2 Humble* packs the libraries and includes in the default include- and library paths from the system and not anymore under `ROS_HOME` which points to `/opt/ros/.../share/ros` on a *ROS 1* setup. Therefore for a *ROS 2* installation, the `include_directories( "${roslib_INCLUDE_DIRS}" )` is not needed and can be commented out:
```
ros2$ sed -i -e '/roslib_INCLUDE_DIRS/ s/^/#/' eeros/CMakeLists.txt
```

Next error corresponds to a [log4cxx bug using std::shard_mutex](https://bugs.archlinux.org/task/71847):
```
...
In file included from /usr/include/log4cxx/log4cxx.h:45,
                 from /usr/include/log4cxx/logstring.h:28,
                 from /usr/include/log4cxx/level.h:22,
                 from /usr/include/ros/console.h:46,
                 from /usr/include/ros/ros.h:40,
                 from /home/lukas/Documents/Projects/vt/src/eeros-project/eeros/src/core/System_POSIX.cpp:10:
/usr/include/log4cxx/boost-std-configuration.h:10:18: error: \u2018shared_mutex\u2019 in namespace \u2018std\u2019 does not name a type
   10 |     typedef std::shared_mutex shared_mutex;
      |                  ^~~~~~~~~~~~
/usr/include/log4cxx/boost-std-configuration.h:10:13: note: \u2018std::shared_mutex\u2019 is only available from C++17 onwards
   10 |     typedef std::shared_mutex shared_mutex;
      |             ^~~
...
```

This can be fixed by an ugly hack:
```
ros2$ sudo sed -i -e 's/STD_SHARED_MUTEX_FOUND 1/STD_SHARED_MUTEX_FOUND 0/;s/Boost_SHARED_MUTEX_FOUND 0/Boost_SHARED_MUTEX_FOUND 1/' /usr/include/log4cxx/boost-std-configuration.h
```
This patches `log4cxx` to use mutexes from Boost and not the std-lib ones. Tests to uses `CXXFLAGS="-std=c++17"` did not work out even the installed G++ Compiler should support C++17.

Next run to compile EEROS with ROS 2 looks promising until it tries to compile the examples:
```
ros2$ ./make.sh
...
[ 59%] Building CXX object examples/ros/CMakeFiles/rosExample.dir/RosExample.cpp.o
.../eeros/examples/ros/RosNodeTalker.cpp:5:10: fatal error: sensor_msgs/Joy.h: No such file or directory
    5 | #include <sensor_msgs/Joy.h>
      |          ^~~~~~~~~~~~~~~~~~~
compilation terminated.
make[2]: *** [examples/ros/CMakeFiles/rosNodeTalker.dir/build.make:76: examples/ros/CMakeFiles/rosNodeTalker.dir/RosNodeTalker.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:1426: examples/ros/CMakeFiles/rosNodeTalker.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
In file included from .../eeros/examples/ros/RosExample.hpp:12,
                 from .../eeros/examples/ros/RosExample.cpp:1:
.../eeros/includes/eeros/control/ros/RosSubscriberLaserScan.hpp:8:10: fatal error: sensor_msgs/LaserScan.h: No such file or directory
    8 | #include <sensor_msgs/LaserScan.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
make[2]: *** [examples/ros/CMakeFiles/rosExample.dir/build.make:80: examples/ros/CMakeFiles/rosExample.dir/RosExample.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:1453: examples/ros/CMakeFiles/rosExample.dir/all] Error 2
make: *** [Makefile:146: all] Error 2
```

As it turns out, `sensor_msgs`, and maybe others, have changed in structure and format.
First they have to be included as a package and in cmake and in the source the include path has to be extended.

For the examples this is `eeros/examples/ros/CMakeLists.txt`:
```
find_package( sensor_msgs REQUIRED )
include_directories( ${sensor_msgs_INCLUDE_DIRS} )
```

And in the following source files the includes and namespaces have to be changed. This is also stated in the [Migration Guide from ROS 1 to ROS 2](http://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Migration-Guide.html):
```
File: eeros/examples/ros/RosNodeTalker.cpp

#include <sensor_msgs/msg/joy.hpp>
#include <sensor_msgs/msg/laser_scan.hpp>
#include <sensor_msgs/msg/battery_state.hpp>

sensor_msgs::Joy -> sensor_msgs::msg::Joy
sensor_msgs::LaserScan -> sensor_msgs::msg::LaserScan
sensor_msgs::BatteryState -> sensor_msgs::msg::BatteryState

----

File: eeros/includes/eeros/control/ros/RosSubscriberLaserScan.hpp
File: eeros/includes/eeros/control/ros/RosPublisherLaserScan.hpp

#include <sensor_msgs/msg/laser_scan.h>

sensor_msgs::LaserScan -> sensor_msgs::msg::LaserScan
```
After this, the imports seems to be fixed but the types have changed which breaks the implementation harshly.



### Testing ROS 2 with Gazebo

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


### Testing a Robot in Gazebo with ROS 2

Based on https://articulatedrobotics.xyz/ready-for-ros-8-gazebo/

Starting ROS 2 with with an UDF (based on xacro): `ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$( xacro demo_robot.urdf.xacro )" -p use_sim_time:=True`.

Second starting RVIZ 2 to see what happens in ROS 2 and the defined robot: `rviz2`. Set the _Fixed Frame_ to _World_. Add a *TF* and check the _Show Names_. Finally add a *Robot Model* and set the parameter _Description Topic_ to _/robot_description_.

For testing without Gazebo, use `ros2 run joint_state_publisher_gui joint_state_publisher_gui` to move the joints.

Next start up Gazebo: `ros2 launch gazebo_ros gazebo.launch.py`

Finally add the Robot-Model from the ROS 2 topic /robot_description to the gazebo world: `ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity my_robot`.

##### Simulation Time

The Parameter `use_sim_time:=True` defines that Gazebo is the source clock. See [ROS 2 - Clock and Time :: ROS Time](http://design.ros2.org/articles/clock_and_time.html#ros-time). This Start-Parameter has to be set on all nodes!

It can be checked via `ros2 topic echo /clock`. When running Gazebo, the Simulation can be paused what is then visible in the console.


### Testing EEROS with ROS 2

There is a `helloworld` [example given in EEROS](https://wiki.eeros.org/getting_started/write_app/use_on_host) which should be tried after the installation. This is not working as expected due to two problems:

1. EEROS is not in the include- nor in the library path
  * Use `link_directories(${EEROS_LIB_DIR})`
  * Use `include_directories(${EEROS_INCLUDE_DIR})`
2. The Library libucl is needed but nowhere mentioned
  * First install libucl: `sudo apt install libucl1 libucl-dev`
  * Link libucl: `target_link_libraries(helloworld PROVATE eeros ucl)`


## Creating a ROS 2 Package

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






