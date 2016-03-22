# Topics

* Root file system build tools

# Root file system build tools

* Introduction   
A file sysytem is necesssary to every system, inlcuding the embedded system. Actually, since embedded system usually has limited storage, the file system play an important role! However, it's very tedious and troublesome to build a file system. That's why we should have a file system building tool. It help us to build a file system in an appropriate way, which makes the whole process easier.   
Let's introduce some file system building tools:
    - Yocto Project   
    The Yocto Project is an **open source** collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products **regardless of the hardware architecture.**
    - OpenWrt Buildroot   
    It is based on a heavily modified Buildroot system. OpenWrt Buildroot is a set of Makefiles and patches that **automates the process of building a complete Linux-based OpenWrt system for an embedded device**, by building and using an appropriate cross-compilation toolchain.

* Related parts of our lab   
In this lab, we will use Yocto to build our rootfs. First, we have to git clone the source code and it will generate a aimge file, which is used for building the rootfs. It takes some time to build the rootfs. After the building, we can find a Yocto-built image file! Then we can do a little test, ex: ssh. 

* Questions about the topic or our lab

