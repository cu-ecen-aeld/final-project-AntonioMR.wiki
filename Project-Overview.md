# AESD_CANbus_Analyzer

## Overview
This project aims to use the CANbus to create a CAN message logger and message statistics analyzer.

The idea is that the project will serve as a tool for developing other designs based on CANbus communications, as well as aiding in diagnostics.

![System block diagram](images/AESD_CANbus_Analyzer.drawio.svg)

## Target Build System
The project intends to use Buildroot as the environment to generate the embedded Linux system.

## Hardware Platform
The project plans to use the [Beaglebone Black](https://www.beagleboard.org/boards/beaglebone-black) hardware as the platform on which the project will be implemented since this board has two CANbus controllers.

Since the board does not include any CAN transceivers, it will be necessary to use external transceivers compatible with the voltage of the Beaglebone Black pins.
Two transceivers based on the [Texas Instrument SN65HVD230](https://www.ti.com/product/SN65HVD230) will be used

## Open Source Projects Used
* [U-boot](https://github.com/u-boot/u-boot)
* [Linux kernel](https://github.com/torvalds/linux)
* [Buildroot](https://buildroot.org/)
* [CAN-Utils](https://github.com/linux-can/can-utils)

## Previously Discussed Content
The project intends to use the knowledge from the course on how to configure and generate a bootloader, kernel, and file system using Buildroot.

The content learned will be used to create configuration scripts, as well as generate the necessary daemons and startup scripts so that the entire system is available after the operating system boots up.

It also aims to use the knowledge gained about threading to allow multiple connections to the system.

Script to clean, save config and build the root file system with builroot as done in assignment 5 repository will be used for this project

## New Content
The CANbus messages will be obtained and using the CAN driver support in the Linux kernel and the user space [CAN-Utils](https://github.com/linux-can/can-utils) library. 

The information obtained from the CANbus will be displayed through a webpage with some configuration parameters.

Additionally, a serial connection to the Beaglebone board will be used as a debugging tool for the system, where log messages will be sent.

## Shared Material
N/A

## Source Code Organization
* Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-AntonioMR](https://github.com/cu-ecen-aeld/final-project-AntonioMR)
* AESD_CANbus_Analyzer code will be hosted in a repository at [https://github.com/AntonioMR/AESD_CANbus_Analyzer](https://github.com/AntonioMR/AESD_CANbus_Analyzer)

## Team project members:

* Antonio Morales

## Schedule Page
[Project schedule](https://github.com/users/AntonioMR/projects/2)