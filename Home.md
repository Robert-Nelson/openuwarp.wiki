# Table Of Contents
1. [Introduction](https://github.com/pikatechnologies/openuwarp/wiki#introduction)
2. [Software](https://github.com/pikatechnologies/openuwarp/wiki#software)
3. [Prerequisites](https://github.com/pikatechnologies/openuwarp/wiki#prerequisites)
4. [Setting Up Development Environment](https://github.com/pikatechnologies/openuwarp/wiki#setting-up-development-environment)
5. [Compiling Firmware Images](https://github.com/pikatechnologies/openuwarp/wiki#compiling-firmware-images)
6. [Flashing Firmware to the µWARP Appliance](https://github.com/pikatechnologies/openuwarp/wiki#flashing-firmware-to-the-µWARP-appliance)
7. [Programming Considerations](https://github.com/pikatechnologies/openuwarp/wiki#programming-considerations)

# Introduction
This is the home page describing how to develop on and use the [open µWARP](http://www.pikatechnologies.com/english/View.asp?x=1296) embedded device from [PIKA Technologies](http://www.pikatechnologies.com/english/view.asp?x=1). This project is intended to create a platform that users with little to no embedded Linux experience can use to create custom software images to run on their µWARP appliance. Those users with advanced Linux knowledge can also use the provided software to customize the µWARP appliance as they require.

# Software
The software that runs on the µWARP appliance is cloned from the [OpenWrt](https://openwrt.org/) project. OpenWrt is described as a Linux distribution for embedded devices. It is mainly installed on routers and other related networking devices to customize what these devices can do. The source code for the PIKA Technologies clone of the OpenWrt software is available [here](https://github.com/pikatechnologies/openuwarp) and is fully compatible with the trunk of the OpenWrt [source code](https://dev.openwrt.org/wiki/GetSource). The only differences are that support for the open µWARP device and a user friendly shell script to ease the transition into using embedded Linux have been added.  

Out of the factory the µWARP comes with advanced router software installed. More details on this software can be retrieved [here](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups#basic-router).

# Prerequisites
In order to use and develop for your µWARP  appliance, you will need the following items:
* µWARP appliance and power supply.
* A WAN connection and/or a router.
* Two network cables.
* A USB key.
* A computer with a wired Ethernet connection.

# Setting Up Development Environment
In order to compile your own software images to run on the µWARP appliance, a Linux distribution must be used. Instructions on setting up a Linux system suitable for compiling µWARP software can be found [here](https://github.com/pikatechnologies/openuwarp/wiki/%C2%B5WARP-Development-Environment).

# Compiling Firmware Images
Once you have created your development environment, you can proceed to compiling your own custom software images to run on the µWARP appliance. Details on how to do this can be found [here](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images).

# Flashing Firmware to the µWARP Appliance 
After compiling your own software image to run on the µWARP appliance, you need to "burn" it to the µWARP. Instructions on how this is accomplished can be found [here](https://github.com/pikatechnologies/openuwarp/wiki/Flashing-Firmware-Image-to-the-%C2%B5WARP-Appliance).

# Programming Considerations
For some more advanced programming considerations when creating your application on the µWARP appliance, there is a document describing various I/O devices and the hardware limitation on the PIKA docs website on the [programming considerations](http://docs.pikatech.com/pages/viewpage.action?pageId=8388866) page. It is recommended reading when you are ready to develop your own application on the µWARP.