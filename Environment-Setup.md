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

First [installing ROS 2](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) based on the main installation guide. Instead of the package `ros-humble-desktop` the package `ros-humble-desktop-full` is used which is the most complete meta-package. It [includes](https://ros.org/reps/rep-2001.html#desktop-full) the desktop package and the simulation which contains rviz2 and other tools.

1. Follow the installation [ROS2-Installation wiki](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)
2. Additionally install Joint-State Publisher GUI: `sudo apt install ros-humble-joint-state-publisher-gui`
3. Additionally install Gazebo: `sudo apt install ros-humble-gazebo-ros-pkgs`
4. Additionally install colcon build tool: `sudo apt install python3-colcon-common-extensions`
5. Additionally install Plotjuggler for visualization: `$ sudo apt install ros-humble-plotjuggler-ros`

**All in all command:** `sudo apt install ros-humble-desktop-full ros-humble-joint-state-publisher-gui ros-humble-gazebo-ros-pkgs python3-colcon-common-extensions ros-humble-plotjuggler-ros`


### EEROS with ROS 2

To install EEROS, follow the [Installation Steps](https://wiki.eeros.org/getting_started/compile_eeros_host) to compile EEROS on the host. The following config.sh.in options should be used:

```
use_simulator=true
use_comedi=false
use_ros=true

ros_setup_script=/opt/ros/humble/setup.bash
```

After the repositories should be cloned with the command `./clone.sh` and built by running `./make.sh`.

#### Changes needed in EEROS for ROS 2

_There is already a fixed version of EEROS in the repositories `eeros_framework` and `ros-eeros` on the branches `ros2`._

Staring the process, gives the following error:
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

###






