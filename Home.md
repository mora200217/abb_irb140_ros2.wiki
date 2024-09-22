Welcome to the abb_irb140_ros2 wiki! Here you will find all the details of the project setup, troubleshooting and tips. 

## How to configure the Coppeliasim with **simROS2**
This is the official CoppeliaRobotics plugin for CoppeliaSim. This allows to connect with ROS2 from either Lua/Python scripts in CoppeliaSim.  Install the package (https://github.com/CoppeliaRobotics/simROS2.git) and build the libraries. 

### How does this works ? 
The repo contains all the source and binaries files for building a dynamic library that will be inserted into the Coppelia Resources. By default, this plugin is added only in Linux, so for MacOS and Windows, you have to build it. The package is made for simple setup, using Colcon. Please read the README.md in the repository, it has many details 

> Personal Tip! If after building the library and trying a simple script in coppelia it crashes, you have to open it from command line, once the ros-humble environment is sourced. 



