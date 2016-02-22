## Topics
* Booting process of an embedded system board
* OS kernel and file system   

## Booting process of an embedded system board
* **Introduction**   
Install kermit-> Install Uboot(a kind of bootloader)-> Set TFTP-> Download kernel and rootf for Uboot   
What's kermit?   
Kermit is a computer file transfer/management protocol.The Kermit protocol supports text and binary file , and is implemented on hundreds of different computer and operating system platforms.   
What's bootloader?  
The boot loader is the first piece of software started by the BIOS or UEFI. It is responsible for loading the kernel with the wanted kernel parameters, and initial RAM disk before initiating the boot process. U-boot is the standard bootloader used in ARM boards. U-boot to ARM is just like windows to desktop. Thus it's very important for ARM.   
What's TFTP?   
TFTP is the abbreviation of Trivial File Transfer Protocol. We can easily see that it is a protocol for file transfer, so we can view it as another form of filezilla! The primary uses of TFTP are in the early stages of nodes booting from a local area network. It has been used for this application because it is very simple to implement. Here we need to download large files (kernel and rootfs) to memory for U-boot. Because of the simplicity of TFTP, we resort ot TFTP!   
* **Related parts of our labs**   
We will do our labs on Nitrogen6X in the future, it's important that we set all the thing down and understand the basic setup for the board.
* **Questions about the topic or our lab**   
Boot loader is the first piece of software started by the BIOS. Then when booting up a computer, what is the first software to be called?
* **Other**  
Start kermit and the terminal should show this:
```
Connecting to /dev/ttyUSB0, speed 115200.
The escape character is Ctrl- (ASCII 28, FS)
Type the escape character followed by C to get back,
or followed by ? to see other options.
----------------------------------------------------
```
## OS kernel and file system
* **Introduction** 
OS is the abbreviation of operating system. It is in charge of memory allocation, scheduling, synchronize and so on. OS has to be bug-free and very reliable.   
File system is in charge of file management. It should know the location of each file and directory and make good use of the hardware.
* **Related parts of our labs**
Every machine need to own an operating system and file system to manage and implement the basic instruction. That is why we need to install the kernel and file system for the ARM board in this lab!

## Supplement: Block vs. flash
* **Introduction**   
Storage devices are classified in two main types: block devices and flash devices. Block devices can be read and written to on a per-block basis, without erasing. Raw flash devices then are driven by a controller on the SoC. They can be read, but writing requires erasing, and often occurs on a larger size than the “block" size.
* **Related parts of our lab**   
In this lab, we have to download many applications on the board's flash memory.

**reference**   
[Boot loader](https://wiki.archlinux.org/index.php/Boot_loaders)   
[TFTP](https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol)

