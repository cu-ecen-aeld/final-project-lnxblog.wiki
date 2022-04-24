# Overview #
This page provide's an overview of Hemanth Nandish contribution to the Remote OS update project

# Video Outline
[Video](https://drive.google.com/file/d/1lLiXZzcpCHlRknfJX3kRM13talOYoLve/view?usp=sharing)

The video demonstrates:

The OS update procedure for the Raspberry Pi 3

1. The video begins by showing the Linux kernel version already flashed to the SD card.
1. Then the board is rebooted to enter the initramfs from the U-boot environment.
1. In the initramfs the dl_flash.sh script is invoked which configures the Ethernet interface and begin downloading the OS image.
1. The downloaded OS is written to the SD card to complete the OS update.

# Challenges
My most difficult challenge when implementing this project were:

* Understanding the Raspberry Pi partitioning scheme for Kernel and RFS.
* The arguments to be provided to kernel command line to get a console and mount the RFS.

# Lessons Learned
The most important topics I learned from this project were:

* U-boot to configure the Linux process
* Initramfs as intermediary OS before booting into the actual OS
