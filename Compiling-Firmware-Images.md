# Introduction
This page details the steps required to compile custom firmware images for your µWARP appliance. [PIKA](http://pikatechnologies.com/english/view.asp?x=1) has created an easy to use script for those users unfamiliar with using [OpenWrt](https://openwrt.org/). Alternatively, you can use OpenWrt Buildroot [directly](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#openwrt-buildroot) to compile the firmware images. Both methods are detailed here.

# User Script
The helper script that PIKA has provided is the recommended way for people new to using a buildroot toolkit for compiling firmware images to start creating images for the µWARP appliance. Even for those who are familiar with using the OpenWrt buildroot, we recommend that the first image be created using this script before proceeding to customization. The following steps describe how to use this script and assume you are using the VM provided by PIKA as described [here](https://github.com/pikatechnologies/openuwarp/wiki/%C2%B5WARP-Development-Environment#using-provided-vm).

## Step 1 - Open Terminal
The first step is to open a terminal window. If you are unsure how to do so, please read [Appendix A](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#appendix-a-open-terminal) below for an example.

## Step 2 - Run the script
Once the terminal window opens, the following commands need to be run to start the script.

```
cd openuwarp
./open-uwarp-build.sh
```


![Running Terminal](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/3-cd-and-run-menu.png)

## Step 3 - Initial Configuration
The first step, shown below, allows 2 options. The first is to check for updates to the source code. If this is your first time running the script, it is recommended that you choose this option. If selected, it will retrieve all of the latest updates for the source code used to compile the firmware images for the µWARP. The second option just moves on to the next question.

![Initial Configuration](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-question1.png)

## Step 4 - Build Options
This step allows for selecting a predefined application set for your image or for selecting your own configuration as seen below. For more details on each of these options, please read their description [here](https://github.com/pikatechnologies/openuwarp/wiki/Pre-Defined-Application-Groups).

![Build Options](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-question2.png)

## Step 5 - Customize Configuration
In this step you can choose to customize the applications to be included in your firmware image.

![Custom Configuration](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-question4.png)


If you select option 1 to customize your configuration, you will be presented with the standard Linux menuconfig prompt menu as shown below. Use the arrow keys to move around the menu, tab key to change options at bottom and space bar to select items in list. When done, save and exit.

![Customize Selections Menu](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-customize.png)

## Step 6 - Build Firmware Image
The final step starts the build or allows you to exit so you can go back and change your selections.

![Start Build](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-question5.png)

## Step 7 - Build Finished
If your build finishes successfully, you will see a message as shown below.

![Build Finished](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-finished.png)


If the build fails, you can look at the **openuwarpbuild.log** found where you ran the script. If you customized your package selections, the first thing to check is that you did not select too many of them.

## Step 8 - Burning Firmware
You can see the images created by your build in the **bin/ar71xx/** folder.

![Build firmware files](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/final-images.png)


You are now ready to burn your new firmware to the µWARP Appliance. Follow these [instructions](https://github.com/pikatechnologies/openuwarp/wiki/Flashing-Firmware-Image-to-the-%C2%B5WARP-Appliance) to do so.

# OpenWrt Buildroot 
This section assumes that you have a Linux system set up to compile OpenWrt images and downloaded the source code for the µWARP Appliance as described [here](https://github.com/pikatechnologies/openuwarp/wiki/%C2%B5WARP-Development-Environment#using-your-own-linux-distribution).

To compile the images, you need to open a terminal window and run the following commands:

Change to the source directory

```
cd openuwarp
```

Get any updates to the source code.

```
git pull
```

Update and install the packages.

```
./scripts/feeds update -a
./scripts/feeds install -a
```

Select the packages you want using the menuconfig.

```
make menuconfig
```

The standard Linux menuconfig prompt menu as shown below will start. Use the arrow keys to move around the menu, tab key to change options at bottom and space bar to select items in list. When done, save and exit.

![Customize Selections Menu](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/build-menu-customize.png)


Now build the image. Add verbosity so you can debug any build errors.

```
make V=99
```

If the build is successful, you can see the images created by your build in the **bin/ar71xx/** folder. You are now ready to burn your new firmware to the µWARP Appliance. Follow these [instructions](https://github.com/pikatechnologies/openuwarp/wiki/Flashing-Firmware-Image-to-the-%C2%B5WARP-Appliance) to do so.

Additional details on how to use the OpenWrt toolkit to compile firmware images can be found on their site [here](http://wiki.openwrt.org/doc/howto/build).

# Appendix A: Open Terminal
This section details how to open a terminal window using the OpenSUSE Linux OS from the provided images detailed in [µWARP Development Environment](https://github.com/pikatechnologies/openuwarp/wiki/%C2%B5WARP-Development-Environment) setup.

First select the start button from the bottom left corner as indicated below:

![Select Start Button](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/1-select-start-menu.png)


Now select the Terminal application as shown:

![Select Terminal](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/2-start-terminal.png)


The Terminal window will open as shown:

![Running Terminal](http://outgoingftp.pikatech.com/open_uwarp/docs/compile/3-cd-and-run-menu.png)