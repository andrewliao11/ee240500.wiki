## Topics
* What is Kermit?
* What is bootloader? 
* What is tftp?

## What is Kermit?
* Introduction
Kermit is a computer file transfer/management protocol.The Kermit protocol supports text and binary file , and is implemented on hundreds of different computer and operating system platforms.
* Related parts of our lab   
In our course, we have to deal with many kind of tools and boards, which may be invented for different computers or platforms. So the high compatibility of Kermit is why we choose it for our file transfer protocol. 

## What is bootloader
* Introduction   
The boot loader is the first piece of software started by the BIOS or UEFI. It is responsible for loading the kernel with the wanted kernel parameters, and initial RAM disk before initiating the boot process.
* Related parts of our lab   
U-boot is the standard bootloader used in ARM boards. U-boot to ARM is just like windows to desktop. Thus it's very important for ARM.

## What is tftp
* Introduction   
TFTP is the abbreviation of Trivial File Transfer Protocol. We can easily see that it is a protocol for file transfer, so we can view it as another form of filezilla! The primary uses of TFTP are in the early stages of nodes booting from a local area network. It has been used for this application because it is very simple to implement.
* Related parts of our lab   
Here we need to download large files (kernel and rootfs) to memory for U-boot. Because of the simplicity of TFTP, we resort ot TFTP!   

**reference**   
[Boot loader](https://wiki.archlinux.org/index.php/Boot_loaders)   
[TFTP](https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol)

