## Topics
* What is Kermit?
* What is bootloader? 
* What is tftp?
* Block vs. flash

## What is Kermit?
* Introduction
Kermit is a computer file transfer/management protocol.The Kermit protocol supports text and binary file , and is implemented on hundreds of different computer and operating system platforms.
* Related parts of our lab   
In our course, we have to deal with many kind of tools and boards, which may be invented for different computers or platforms. So the high compatibility of Kermit is why we choose it for our file transfer protocol. 
* Other  
Start kermit and the terminal should show this:
```
Connecting to /dev/ttyUSB0, speed 115200.
The escape character is Ctrl- (ASCII 28, FS)
Type the escape character followed by C to get back,
or followed by ? to see other options.
----------------------------------------------------
```


## What is bootloader
* Introduction   
The boot loader is the first piece of software started by the BIOS or UEFI. It is responsible for loading the kernel with the wanted kernel parameters, and initial RAM disk before initiating the boot process.
* Related parts of our lab   
U-boot is the standard bootloader used in ARM boards. U-boot to ARM is just like windows to desktop. Thus it's very important for ARM.
* Questions about the topic or our lab   
According to wikipedia, boot loader is the first piece of software start by the BIOS. So what is the first program started bt the computer, file system or OS?

## What is tftp
* Introduction   
TFTP is the abbreviation of Trivial File Transfer Protocol. We can easily see that it is a protocol for file transfer, so we can view it as another form of filezilla! The primary uses of TFTP are in the early stages of nodes booting from a local area network. It has been used for this application because it is very simple to implement.
* Related parts of our lab   
Here we need to download large files (kernel and rootfs) to memory for U-boot. Because of the simplicity of TFTP, we resort ot TFTP!   
* Questions about the topic or our lab   
Are there any other uses of tftp except for booting?

## Block vs. flash
* Introduction   
Storage devices are classified in two main types: block devices and flash devices. Block devices can be read and written to on a per-block basis, without erasing. Raw flash devices then are driven by a controller on the SoC. They can be read, but writing requires erasing, and often occurs on a larger size than the “block" size.
* Related parts of our lab   
In this lab, we have to download many applications on the board's flash memory.

**reference**   
[Boot loader](https://wiki.archlinux.org/index.php/Boot_loaders)   
[TFTP](https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol)

