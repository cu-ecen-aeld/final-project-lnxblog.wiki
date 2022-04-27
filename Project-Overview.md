# Overview #

The procedure for flashing an operating system image for an embedded computer like the Raspberry Pi involves plugging the flash storage card into an SD card reader and flashing it. It would be more convenient to perform this OS update over an interface like Ethernet or Wifi thus avoiding the need to unplug and replug the SD card each time. The aim of this project is to provide the ability to update the Raspbian OS on a Rpi over an ethernet connection. The tool will be developed as a shell script which will run within the initramfs.

**Goals**
1. Implement functionality to update kernel image over Ethernet
2. Implement functionality to update root filesystem over Ethernet

**Motivation**
1. Understand partitioning schemes used for booting an OS on Raspberry Pi.
2. Understand and leverage bootloaders for the booting procedure.
3. Develop a shell script that runs on the initramfs and performs the file transfer.

# Block Diagram #
![final_proposal](https://user-images.githubusercontent.com/13454264/160255870-a4d116f5-a216-4024-b0e5-0393f6ac0516.jpg)
![bootflow](https://user-images.githubusercontent.com/13454264/160255877-cff3be90-12ef-40a0-be39-dfc52b1e6c9e.jpg)

# Target Build System #
Buildroot

# Hardware Platforms Used #
Raspberry Pi 3B

# Open Source Projects Used #
1. [U-boot](https://source.denx.de/u-boot/u-boot)
2. [BusyBox](https://busybox.net/)
3. [QEMU](https://www.qemu.org/) (for testing purposes)

# Previously Discussed Content #
## Assignments ##
1. Assignment 3 (Initramfs)
2. Assignment 4 (Buildroot setup)

# New Content #
1. Setting up U-Boot bootloader
2. Setting up initramfs
3. Filesystem and partitioning schemes

# Shared Material #
N/A

# Source Code Organization #
Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-lnxblog](https://github.com/cu-ecen-aeld/final-project-lnxblog)

Detailed explanation of project at [https://github.com/lnxblog/ecen_5713_final_project](https://github.com/lnxblog/ecen_5713_final_project)

# Future Work #
1. Currently for entering into initramfs, the user needs to manually enter the command on the U-boot console. Automating this step will be beneficial for testing purposes.
2. The kernel image being used for initramfs is the same one that is flashed. If this kernel gets corrupted during the update, the initramfs will fail to boot. A separate kernel for initramfs will make the tool more robust.
3. Lastly a more generic framework is needed like the ones used in SWupate or Mender. Building binaries like U-boot with environment commands needs to be automated.

# Team project members: #
Hemanth Nandish (Role: SW Engineer) | [Hemanth.Nandish@colorado.edu](Hemanth.Nandish@colorado.edu)

# Schedule Page #
[Link](https://github.com/cu-ecen-aeld/final-project-lnxblog/wiki/Project-Schedule)


