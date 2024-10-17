# AESD_CANbus_Analyzer

## Overview
TBD: Add your project overview, including goals and motivation.
This project aims to use the CANbus to create a CAN message logger and message statistics analyzer.
The idea is that the project will serve as a tool for developing other designs based on CANbus communications, as well as aiding in diagnostics.

![System block diagram](/images/AESD_CANbus_Analyzer.drawio.svg)

## Target Build System
The project intends to use Buildroot as the environment to generate the embedded Linux system.

## Hardware Platform
The project plans to use the Beaglebone Black hardware as the platform on which the project will be implemented since this board has two CANbus controllers.
Since the board does not include any CAN transceivers, it will be necessary to use external transceivers compatible with the voltage of the Beaglebone Black pins.
TBD: Add links to the hardware used.

## Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

## Previously Discussed Content
The project intends to use the knowledge from the course on how to configure and generate a bootloader, kernel, and file system using Buildroot.
The content learned will be used to create configuration scripts, as well as generate the necessary daemons and startup scripts so that the entire system is available after the operating system boots up.
It also aims to use the knowledge gained about threading to allow multiple connections to the system.

## New Content
The information obtained from the CANbus will be displayed through a webpage with some configuration parameters.
Additionally, a serial connection to the Beaglebone board will be used as a debugging tool for the system, where log messages will be sent.

## Shared Material
N/A

## Source Code Organization
TBD: Modify the content below:

* Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-AntonioMR](https://github.com/cu-ecen-aeld/final-project-AntonioMR)
* AESD_CANbus_Analyzer code will be hosted in a repository at [https://github.com/AntonioMR/AESD_CANbus_Analyzer](https://github.com/AntonioMR/AESD_CANbus_Analyzer)
* [TBD] Other repositories

## Team project members:

* Antonio Morales

## Schedule Page
[Project schedule](https://github.com/users/AntonioMR/projects/2)
[Project schedule](https://github.com/users/AntonioMR/projects/2)