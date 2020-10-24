* [How do I determine the IP address of the µWARP appliance?](https://github.com/pikatechnologies/openuwarp/wiki/FAQ#obtaining-the-ip-address-of-the-%C2%B5warp)
* [How do I know which Ethernet port is the WAN or LAN side?](https://github.com/pikatechnologies/openuwarp/wiki/FAQ#wan-and-lan-ethernet-ports)
* [My load build failed. What do I do?](https://github.com/pikatechnologies/openuwarp/wiki/FAQ#load-build-failed)
* [The µWARP appliance will not boot or keeps restarting. How do I recover it?](https://github.com/pikatechnologies/openuwarp/wiki/FAQ#%C2%B5warp-recovery)

### Obtaining the IP address of the µWARP
The current IP address of the ports of the µWARP appliance can be retrieved by placing an empty USB key into the open USB port of the appliance. The LEDs will briefly turn RED then GREEN again. At this point the USB key can be removed. There will be a log file called _**uwarp-info.txt**_ on the USB key in a folder called _**uwarp**_ that will show the current IP information of the Ethernet ports of the µWARP.

### WAN and LAN Ethernet ports
The Ethernet port that corresponds to the WAN side of the µWARP appliance is the one that is labelled **A** on the case. The Ethernet port that is labelled **B** on the case corresponds to the LAN side.

### Load Build Failed
If the build fails and you are using the [user script](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#user-script) you should consult the _**openuwarpbuild.log**_ to find out what went wrong. If running **make** on the command line you should run it as **make V=99** to make sure you get the error message.

The following items are the most common for build failures.
* If you have customized the applications installed on your WARP using the menuconfig system you may have selected too many applications and run out of space. Look for errors near the end of the build describing a lack of space generating the image files. To resolve this issue, you need to remove packages from your selected build options.
* An application selected to build may fail to compile. If this happens, check for updates using the [user script](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#user-script) or by getting updates to code and packages as described in using [OpenWRT Buildroot](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#openwrt-buildroot).

### µWARP Recovery 
If your µWARP appliance will not boot up fully or keeps resetting, it can be recovered using a tftp server on your local network. We recommend using [tftpd32](http://tftpd32.jounin.net/tftpd32.html) if you are using Windows. Atftpd or similar can be used if you are using Linux.

Once you have a tftp server configured, you need to do the following items:
* Place a known good factory image for the µWARP appliance in the base folder of your tftp server. The file must be renamed **uwarp16.bin** for use. PIKA has provided a copy you can use on their ftp server [here](http://outgoingftp.pikatech.com/open_uwarp/factory-image/uwarp16.bin).
* The computer with the tftp server must be on the same network segment as the µWARP appliance.
* The computer with the tftp server must be programmed with or respond to requests for IP address 192.168.44.27.

Once the tftp server is ready, connect the WAN side of µWARP to the same network segment as the tftp server and plug in the appliance. On the third failed boot attempt, the µWARP will automatically download and flash the **uwarp16.bin** to the appliance and reboot. You will now have a usable µWARP again.