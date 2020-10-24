# Introduction
There are two ways to burn the firmware to your µWARP appliance. They are:
* Using a USB key.
* Through the web GUI installed in the predefined application [groups](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups) provided by PIKA.

# USB Key
You can flash new firmware to the µWARP appliance by using a USB key. It is recommended that you use a standard vfat formatted USB key to accomplish this. The following steps detail the process.

* Copy your recently compiled firmware from the _**bin/ar71xx/**_ folder where you compiled the firmware earlier to the base directory of your USB key. If you wish to retain your current settings but update the firmware, use the _**openwrt-ar71xx-generic-uwarp-ar7420-squashfs-sysupgrade.bin**_ file. If you wish to completely wipe your old image including all settings, use the _**openwrt-ar71xx-generic-uwarp-ar7420-squashfs-factory.bin**_ file. 
* **NOTE:** Make sure you are not logged into the µWARP in any way. This includes logging out of any GUI or ssh sessions.
* Place the USB key into the open port of the µWARP appliance. After a brief pause, the lights will turn red to indicate that the firmware is being burnt.
* After a minute or so, the unit will reboot. After the reboot and several seconds, the lights will turn RED. Once they turn GREEN again, it is safe to remove the USB key.
* There will be a log file called _**uwarp-upgrade.log**_ on the USB key in a folder called _**uwarp**_ that will detail the status of your upgrade.


# Luci Web GUI
You can flash firmware images using the Luci web GUI on the µWARP appliance. This GUI is included in the default image flashed on the µWARP appliance when you purchase it. It is also installed if you use any of the [predefined package groups](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups) provided by PIKA to create your image. The following steps assume a default configuration of the µWARP with no changes applied to its network settings. Adjust the following steps to match your network settings if you have changed them. 

## Step 1 - Log In to GUI
To log into the GUI on the µWARP, you must be connected to the network on the LAN side of the µWARP. It will serve an IP address in the 192.168.33.X subnet by default. You can retrieve an address on that subnet from the DHCP server on the µWARP or program a static IP on that subnet to connect. Once completed, enter address 192.168.33.1 into your web browser to connect to the µWARP. The default user is **root** and password is **pikapika** to access the GUI.

![Log In to GUI](http://outgoingftp.pikatech.com/open_uwarp/docs/instructions/login-to-gui.png)

## Step 2 - Browse to Flash Firmware
From the top menu, select the **System** tab and from the drop down menu select the **Backup / Flash Firmware** option as shown.

![Select Flash Firmware](http://outgoingftp.pikatech.com/open_uwarp/docs/instructions/1-select-flash-firmware.png)

## Step 3 - Upload and Flash Firmware
Once the _**Flash Operations**_ page loads, go to the bottom of the page and select the **Choose File** button as high lighted below. Browse to where your _**openwrt-ar71xx-generic-uwarp-ar7420-squashfs-sysupgrade.bin**_ file is, usually in the _**bin/ar71xx/**_ folder where you compiled the firmware earlier and select it. Then press the _**Flash Image**_ button as shown to flash the new firmware. 

**NOTE:** Only the _**openwrt-ar71xx-generic-uwarp-ar7420-squashfs-sysupgrade.bin**_ file should be flashed this way, never the _**openwrt-ar71xx-generic-uwarp-ar7420-squashfs-factory.bin**_ file.

![Flash Firmware](http://outgoingftp.pikatech.com/open_uwarp/docs/instructions/2-choose-firmware-file.png)


The file will upload to the unit and the flashing will begin. After a couple of minutes your µWARP appliance will be ready to use with your new firmware.