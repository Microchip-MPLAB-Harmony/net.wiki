# Net Overview
This Wiki provides a brief overview of MPLAB Harmony support for networking and TCP/IP.

# Description
This repository contains a variety of TCP/IP-related firmware projects that demonstrate the capabilities of the [MPLAB Harmony 3](https://www.microchip.com/mplab/mplab-harmony) networking. Each example application project describes its hardware setup, block diagram, requirements, hardware compatibility and operation. Many of these applications can be used as the basis for fully featured products. This repository also contains drivers for Ethernet controllers (MACs) that are used in the projects. It contains templates that can be used to make configuring a new networking project a matter of just a few mouse clicks.

Prior to using this demonstration, it is recommended to review the MPLAB Harmony Release Notes (`tcpip_release_notes.pdf`) for any known issues. It is located in the [net/doc](https://github.com/Microchip-MPLAB-Harmony/net/tree/master/doc) folder.

The sample demonstration projects are in the [net/apps](https://github.com/Microchip-MPLAB-Harmony/net/tree/master/apps) folder. The MAC drivers are found in the net/driver folder. Utilities that are needed for the TCP/IP stack are found in the [net/utilities](https://github.com/Microchip-MPLAB-Harmony/net/tree/master/utilities) folder.

![Microchip Technology](images/Important%20Star.png)
**Important!** This repository only contains the files for the network applications, drivers and templates. Although you can build the applications standalone from within this repository, you will not be able to run the MHC or regenerate the code without the other Harmony repositories. Please refer to the MPLAB Harmony Release Notes in the [net/doc](https://github.com/Microchip-MPLAB-Harmony/net/tree/master/doc) for the other Harmony repositories required to work with this one.

# Legal
Please review the Software License Agreement (mplab_harmony_license.txt) prior to using MPLAB Harmony. It is the responsibility of the end-user to know and understand the software license agreement terms regarding the Microchip and third-party software that is provided in this installation. A copy of the agreement is available in the [net/doc](https://github.com/Microchip-MPLAB-Harmony/net/tree/master/doc) folder of your MPLAB Harmony installation.

# MPLAB Harmony TCP/IP Stack Key Features
* Multiple interfaces - Ethernet and/or Wi-Fi interfaces are supported 
* Dual stack with IPv4 and/or IPv6 support: 
  * UDP and TCP sockets are capable of supporting either/or IPv4/IPv6 connections 
* Fully dynamic: 
  * Stack initialization/deinitialization 
  * Up/down interface 
  * Resource management 
  * Module configuration 
* Improved modularity and stack layout: 
  * The stack uses the drivers and services provided by the MPLAB Harmony framework. This improvement offers better isolation, modularity, and maintainability of the stack. 
* Run-time configuration through the TCP/IP console: 
  * The stack uses the System Console and Debug system services 
* Interrupt driven operation 
* RTOS friendly, with easy RTOS integration: 
  * OSAL calls are added in all stack modules for multi-threading support 
* The BSD layer compatibility has been greatly improved, new dynamic socket options have been added as well as IPv6 support. 
* Run time benchmarking support using standard industry tools - iperf 
* The MPLAB Harmony file system (SYS FS) is used by the HTTP, FTP, SNMP, modules, among others. This makes the stack independent of the specific file structure of a particular media and allows web page storage on a multitude of storage media. 
* The stack uses the high performance MPLAB Harmony Cryptographic Library, which is a very efficient and modern implementation supporting the latest encryption and key exchanges algorithms 
* The stack security has been greatly improved by adding support of the modern wolfSSL TLS libraries 

# MPLAB Harmony TCP/IP Stack Design
![Microchip Technology](images/core_arch.png)
![Microchip Technology](images/services_arch.png)

The MPLAB Harmony TCP/IP Stack is designed as a part of a system running other applications, middleware, etc. Therefore, it makes use of the system services that are available to other modules in the system or to the application, such as: 
* File system 
* System interrupts 
* System timers 
* System device drivers 
* System command processor 
* System console 
* System debug services 

# MPLAB Harmony TCP/IP Stack Utilities
The MPLAB Harmony TCP/IP Stack includes the following utilities: 
* MPFS2 - The MPFS2 Java utility that assists the application in generating the MPFS image of the files needed by the Web server has been updated. 
* TCP/IP Discoverer - The TCP/IP Discoverer Java utility is useful in discovering the Microchip devices running the TCP/IP stack present in a network segment. The utility has been updated to support   IPV6 too. 

# MPLAB Harmony TCP/IP Stack Demonstrations
See the [release notes](https://github.com/Microchip-MPLAB-Harmony/net/blob/master/release_notes.md) for a complete list of the TCP/IP demonstrations that are part of this release.
