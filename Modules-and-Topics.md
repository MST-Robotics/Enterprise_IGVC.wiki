# Modules and Topics

## Overview

This page contains the details of what each system module does, and which
modules publish and subscribe to which topics. It is intended to give an
overview of how the system is built and how everything fits together.

## Arduino Modules

In order to setup the arduino editor to work with ros you should follow this tutorial:
http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup
It is not necessary to build the arduino editor from source but pay close attention to "Install ros_lib into the Arduino Environment" as this describes the process that allows you to compile the ros code for arduino.

### imu
* **Description**: IMU reader board
* **Advertises**: imu
* **Subscribes**: -

### motor
* **Description**: Motor controller board
* **Advertises**: -
* **Subscribes**: cmd_vel, indicator_light

## ROS Packages

### mst_colorstat
* **Description**: Vision module
* **Advertises**: image_stat
* **Subscribes**: camera/image_raw

### mst_control
* **Description**: Control module
* **Advertises**: cmd_vel, indicator_light
* **Subscribes**: nav_twist, target, joy

### mst_navigation
* **Description**: Navigation module
* **Advertises**: nav_twist, map
* **Subscribes**: target, image_stat, _image_edges_

### mst_position
* **Description**: GPS and IMU sensing module
* **Advertises**: target, vo, move_base_simple/goal
* **Subscribes**: imu, fix

## ROS Graph

![ROS Graph](rosgraph.png "ROS Graph")

[![ROS Graph](rosgraph.png "ROS Graph")](rosgraph.png)