# Introduction
The [user script](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#user-script) provided as part of the build environment provides several predefined sets of packages. This document describes them in greater detail.

# Use Notes: All Groups
There are several items that are enabled for all variants of the package sets on the µWARP appliance. These include:
* Current IP address of the ports of the µWARP appliance can be retrieved by placing an empty USB key into the open USB port of the appliance. The LEDs will briefly turn RED then GREEN again. At this point the USB key can be removed. There will be a log file called _**uwarp-info.txt**_ on the USB key in a folder called _**uwarp**_ that will show the current IP information of the Ethernet ports of the µWARP.
* New firmware can be applied to the µWARP appliance using a USB key and following these [instructions](https://github.com/pikatechnologies/openuwarp/wiki/Flashing-Firmware-Image-to-the-%C2%B5WARP-Appliance#usb-key).
* A USB key inserted into the µWARP appliance will be automatically mounted in the **/mnt/usbhd-sdaX** folder where X is the partition number of the partitions on your USB key. This is usually **/mnt/usbhd-sda1**.
* You can ssh into the µWARP appliance on the LAN side using the default user of **root** and password of **pikapika**

# Basic Router
This package set provides enhanced router functionality for the µWARP appliance. It includes a web GUI that can be accessed from the LAN side of the µWARP for configuring your router. It includes settings for the Ethernet ports, firewall, DHCP server and other router functions.

To log into the GUI on the µWARP, you must be connected to the network on the LAN side of the µWARP. It will serve an IP address in the 192.168.33.X subnet by default. You can retrieve an address on that subnet from the DHCP server on the µWARP or program a static IP on that subnet to connect. Once completed, enter address 192.168.33.1 into your web browser to connect to the µWARP. The default user is **root** and password is **pikapika** to access the GUI.


![Log In to GUI](http://outgoingftp.pikatech.com/open_uwarp/docs/instructions/login-to-gui.png)


After logging in to the GUI, you can use it to program most router functions. The GUI gives you more control over setting up your router than a standard off the shelf router.


# Asterisk
This package set includes all the functionality of the [Basic Router](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups#basic-router) above but also includes a version of [Asterisk](http://www.asterisk.org/get-started) 11 PBX. Asterisk is an open source PBX for creating a phone system provided by [Digium Inc](http://www.digium.com/en/). 

The configuration files for asterisk are found in the standard location of _**/etc/asterisk/**_ folder. You can ssh into the unit as described above in [Use Notes](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups#use-notes-all-groups) to edit and configure your Asterisk server.

# VPN
This package set includes all the functionality of the Basic router above but also  includes the [openvpn](http://openvpn.net/index.php/about-menu/about-us.html) application for creating a Virtual Private Network (VPN) connection.