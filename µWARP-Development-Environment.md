# Introduction
In order to compile your own images to run on the µWARP appliance, a Linux distribution must be used. PIKA has created a Virtual Machine image and an [ISO](http://en.wikipedia.org/wiki/ISO_image) image based on [openSUSE](http://www.opensuse.org) 13.1 to make this easier. It includes the source code, a pre-compiled tool-chain and all required applications needed to compile images for the µWARP appliance. Alternatively, if you are already a Linux user, you can install all the required tools on your operating system.

Unless you are an advanced Linux user familiar with compiling images, it is recommended that you take advantage of PIKA's provided image files. It will be faster to create images as the source code and a pre-compiled tool-chain are provided in the image and it has been tested to confirm that building of images works.

# Notes on Using Images
The following notes apply to using the provided VM or ISO file as described below.
* The Operating system is OpenSUSE 13.1 built with [SUSE Studio](https://susestudio.com/)
* The uwarp user is logged in automatically on start up.
* There are two users created by default. They can be updated after first boot.
* User **uwarp** with password **pikapika**
* User **root** with password **pikapika**


# Using Provided VM
PIKA has provided a VM in the Virtual Machine Disk ([VMDK](http://en.wikipedia.org/wiki/VMDK)) format. This is the format created by [VMWare](http://www.vmware.com/) for virtual machines. It is supported in their applications like VMWare Player (free for Linux and Windows) and VMWare Fusion for MAC. 

## VMWare Player
This section describes installing and opening the provided VM from PIKA using the free application, VMWare Player, from [VMWare](https://www.vmware.com). This is the recommended method for users who are using a Windows or Linux operating system. The following instructions are the same for both Windows and Linux operating systems. The following instructions were tested using version 6.0.1 of VMWare Player.

### Step 1 - Download and Install
Download the free VMWare Player application from VMWare from their [website](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/6_0) and save to your desktop. Now run the application to install VMWare player on your desktop. If you need further instructions on this they can be found in the [VMWare Player documentation](https://www.vmware.com/pdf/desktop/vmware_player601.pdf).

### Step 2 - Download Provided VM
Download the VM provided by PIKA from [here](http://outgoingftp.pikatech.com/open_uwarp/OpenSUSE_13.1_Open__uWARP_development-1.0.0.zip) and save it to your machine. Browse to where you downloaded the file and extract the zip file.

### Step 3 - Import VM
Open the VMWare Player application and from the right hand side, select "Open Virtual Machine" as seen in the picture below. 

![Open Virtual machine](http://outgoingftp.pikatech.com/open_uwarp/docs/vm-open/1-open-vm.png)


Now browse to where you extracted the zip file and select the **OpenSUSE_13.1_Open__uWARP_development.i686-1.0.0.vmx** file and press **open** as shown.

![Select ovf image](http://outgoingftp.pikatech.com/open_uwarp/docs/vm-open/2-select-vmx-file.png)


When the open is complete, select the **OpenSUSE_13.1_Open__uWARP_development.i686-1.0.0** option from the list on the left and then press play as shown.

![Play Virtual Machine](http://outgoingftp.pikatech.com/open_uwarp/docs/vm-open/3-play-vm.png)


Once the virtual machine finishes booting, you will be logged in automatically as the **uwarp** user using the default password of "**pikapika**".

![Log into Virtual Machine](http://outgoingftp.pikatech.com/open_uwarp/docs/vm-open/5-fully-booted.png)


### Step 4 - Compiling Firmware Images
You can now go to compiling images for your µWARP appliance. The easy to use script is the recommended way to start compiling images for your appliance. Details are found [here](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#user-script).

# Using Provided ISO
PIKA has also provided a _preload_ ISO file that can be retrieved [here](http://outgoingftp.pikatech.com/open_uwarp/OpenSUSE_13.1_Open__uWARP_development.i686-1.0.1.preload.iso). The difference between this and a regular Linux install ISO file is that it will not ask any questions during the install except for confirmation of formatting the disk of the machine it is running on. You can use this ISO to install to the hard drive of a spare computer or using any Virtual Machine tool of your choice. An example of installing this ISO into a VM can be found in [Appendix A](https://github.com/pikatechnologies/openuwarp/wiki/%C2%B5WARP-Development-Environment#appendix-a-using-iso-to-create-vm) below.

It is also possible to burn the ISO file to a DVD for installing on a computer. **WARNING:** If you plan on using this ISO file to install on a computer, be aware that it does not give you the option to select partition you want to install on, it will format your entire hard disk. It is recommended to use this ISO for install on a computer only if you can wipe the entire hard drive.

# Using Your Own Linux distribution
If you wish to use your own Linux distribution you can do so. Making sure that all the tools required to compile images for the µWARP appliance is not guaranteed so please only using this option if you are experienced Linux user who has compiled with a toolchain before. The following steps need to be followed to set up you Linux environment. The following steps were performed using an Ubuntu 12.04 32-bit OS and may need to be modified for your OS.

## Step 1 - Install Required Tools
The following line will install all of the required tools to a base Ubuntu 12.04 system.
```
sudo apt-get install build-essential subversion git-core libncurses5-dev zlib1g-dev \
gawk flex quilt libssl-dev xsltproc libxml-parser-perl mercurial bzr ecj cvs unzip \
git-cvs git-svn git-gui gitk gitweb subversion-tools bison flex zlib1g-dev openssh-server
```

Details for setting up the build environment on additional Linux operating systems can be found [here](http://wiki.openwrt.org/doc/howto/buildroot.exigence) on the [OpenWrt site](https://openwrt.org/).

## Step 2 - Download Source
To Download the source code for the µWARP appliance, do the following on the command line:
```
git clone https://github.com/pikatechnologies/openuwarp.git
cd openuwarp/
```

## Step 3 - Compiling Firmware Images
You can now go to compiling images for your µWARP appliance. The easy to use script is the recommended method to compile your first images for the appliance. Details are found [here](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#user-script). If you wish to go straight to using the OpenWRT toolkit, then please read [here](https://github.com/pikatechnologies/openuwarp/wiki/Compiling-Firmware-Images#openwrt-buildroot).

# Appendix A: Using ISO to Create VM
For whichever VM tool you use to create a VM from the PIKA supplied ISO, we recommend the following minimum settings for your VM:
* 1GB RAM
* 20GB Hard drive space
* Network port connected to internet through host (mandatory)

The ISO image can be downloaded from [here](http://outgoingftp.pikatech.com/open_uwarp/OpenSUSE_13.1_Open__uWARP_development.i686-1.0.1.preload.iso). The following are two examples of using the ISO to create a VM using different tools.

## Parallels for MAC
[Parallels desktop](http://www.parallels.com/products/desktop/) is the most common method for installing Virtual Machines on a MAC. This section details using Parallels to create a VM using the ISO file supplied.

### Step 1 - Download the ISO
Download the latest ISO from PIKA FTP server [here](http://outgoingftp.pikatech.com/open_uwarp/OpenSUSE_13.1_Open__uWARP_development.i686-1.0.1.preload.iso).

### Step 2 - Install using Parallels
Open parallels and select **Install ... from A DVD or image file** as shown.

![Install using ISO](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/1-install-iso.png)

Now select **Image File** and drag and drop your ISO downloaded in step 1.

![Select ISO](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/2-select-iso.png)


After selecting the ISO, you will see the following warning. Just select **Continue** at the bottom right.

![Operating System Not Found](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/3-operating-system-not-found.png)


You will now be prompted with option to select the Operating System. Browse the Menu to **Other Linux --> OpenSUSE Linux** and select it. After selection you will see the following. Select **Continue** at the bottom right. 

![Selected OpenSUSE](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/5-operating-system-selected.png)


You can now select where you want to save your VM, default location is usually fine here. You should now check the **Customize Settings** check box as shown before hitting **continue**.

![Customize hardware](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/6-customize-hardware.png)


You should select 1GB or more for the amount of RAM to use.

![1GB RAM](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/7-memory-1GB.png)


You should select 20GB or more for your Hard Drive size.

![20GB Hard Drive](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/8-hard-drive-20GB.png)


You should now see the following settings in your VM configuration. Click **Continue** to start the install.

![Ready to install](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/9-ready-install.png)


The VM will start and run the ISO. You will see several options, do not change from default of install as shown.

![Starting Install](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/10-starting-install.png)


Before the install starts, you will be prompted with one question as shown below. Select **YES** so the ISO will use your whole VM disk.

![Destroy VM Disk](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/11-select-destroy-sda.png)


You will then see the following screen while the disk installs. This may take several minutes depending on the speed of your machine.

![Wait while loading](http://outgoingftp.pikatech.com/open_uwarp/docs/parallels-install-iso/12-wait-while-loading.png)


Once the virtual machine finishes installing, it will reboot and you will be logged in automatically as the **uwarp** user using the default password of "**pikapika**".

![Log into Virtual Machine](http://outgoingftp.pikatech.com/open_uwarp/docs/vm-open/5-fully-booted.png)