cmake_minimum_required(VERSION 3.8)  # Minimum required CMake version (ROS 2 commonly uses 3.8+)

project(diffbot_control)  # Name of your ROS 2 package

# Enable extra compiler warnings for GCC/Clang (helps catch bugs early)
if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)  # Turn on strict warning checks
endif()

# -------------------------------
# Find required ROS 2 dependencies
# -------------------------------

find_package(ament_cmake REQUIRED)          # ROS 2 build system support
find_package(rclcpp REQUIRED)               # ROS 2 C++ client library
find_package(hardware_interface REQUIRED)   # ROS 2 control hardware abstraction layer
find_package(pluginlib REQUIRED)            # Plugin system for dynamic loading
find_package(rclcpp_lifecycle REQUIRED)     # Lifecycle-managed ROS nodes

# -----------------------------------------
# Tell compiler where to find header files
# -----------------------------------------

include_directories(include)  # Any headers in /include can be used in source code

# -----------------------------------------
# Build the hardware interface as a library
# -----------------------------------------

add_library(diffbot_system SHARED          # Create a shared library (.so file)
  src/diffbot_system.cpp                  # Source file that implements the hardware interface
)

# Attach ROS 2 dependencies to this library target
ament_target_dependencies(diffbot_system
  rclcpp
  hardware_interface
  pluginlib
  rclcpp_lifecycle
)

# -----------------------------------------
# Export plugin so ROS 2 can load it at runtime
# -----------------------------------------

pluginlib_export_plugin_description_file(
  hardware_interface
  diffbot_control.xml   # XML file describing this plugin to ROS 2
)

# -----------------------------------------
# Installation rules (where files go after build)
# -----------------------------------------

install(TARGETS diffbot_system            # Install compiled shared library
  DESTINATION lib                         # Put it in install/lib
)

install(DIRECTORY include/                # Install header files
  DESTINATION include                     # Put them in install/include
)

install(FILES diffbot_control.xml         # Install plugin description file
  DESTINATION share/${PROJECT_NAME}       # Put it in install/share/diffbot_control
)

# -----------------------------------------
# Final ROS 2 package export
# -----------------------------------------

ament_package()  # Marks this folder as a ROS 2 ament package (must be LAST)