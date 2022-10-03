# Environment Setup

The following setup is needed in the end:
1. [ROS](https://www.ros.org/)
2. [EEROS](https://eeros.org/)
3. [Gazebo](https://gazebosim.org/home)

## Obstacles

### No Ubuntu

All tutorials and howtos from **ROS** including the whole installation process depends hardly on Ubuntu, RHEL or Windows. As I am working primary on ARCH I installed the newest ROS-Release *(humble)* on via [AUR ros2-humble](https://aur.archlinux.org/packages/ros2-humble).

This is working quite well as soon as it comes to install **EEROS**: `find_package(ROS)` throws an error which cannot be easily solved.

### Ubuntu 22.04 LTS

In Ubuntu 22.04 LTS everything works as written in the [ROS2-Installation wiki](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html). Again no chance to install EEROS due to the same Error as on ARCH.

### ROS2 and EEROS

Having some more libraries installed in Ubuntu 22.04 LTS (libros-dev, libros1), cmake was able to locate ROS but then the compilation failed due to missing header files.

**EEORS is not yet capable of working with ROS2.**

### ROS Noetic

There is no ROS noetic repository available for newer versions of Ubuntu: http://packages.ros.org/ros/ubuntu/dists/
The latest one is *focal* which is **Ubuntu 20.04 LTS**.

### EEROS Demo: Hello World

There is a `helloworld` [example given in EEROS](https://wiki.eeros.org/getting_started/write_app/use_on_host) which should be tried after the installation. This is not working as expected due to two problems:

1. EEROS is not in the include- nor in the library path
2. The Library libucl is needed but nowhere mentioned




