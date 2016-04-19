# Topics
* Source code debugger
* System emulator (e.g., QEMU)
# Source code debugger
* Introduction   
A debugger or debugging tool is a computer program that is used to test and debug other programs. Some debuggers operate on a single specific language while others can handle multiple languages transparently. For C and C++, we use gdb; for Python, we use pdb. For multiple language debigger, if the main target program is written in COBOL but calls assembly language subroutines and PL/1 subroutines, the debugger may have to **dynamically switch modes**.   
    - gdb: The GNU Project debugger, allows you to see what is going on "inside" another program while it executes or what another program was doing at the moment it crashed. gdb can do four main kinds of things to help you catch bugs in the act: 
        - Start your program, specifying anything that might affect its behavior.
        - Make your program stop on specified conditions.
        - Examine what has happened, when your program has stopped.
        - Change things in your program, so you can experiment with correcting the effects of one bug and go on to learn about another.    

        If you want to use gdb for debugging, add the "-g" tag:   
        ```gcc -g -o test test.c```
    - pdb operates the similar way, but you have to ```import pdb```, the execute in Python is like this:
    ![alt text](http://i.imgur.com/peUevev.png "Logo Title Text 1")
* Related parts of our lab   
In this lab, we will use gdb on Linux. Like this ```$ gdb helloworld-i386```. And install it on Nitrogen6X.

* Questions about the topic or our lab  
No
# System emulator (e.g., QEMU)

* Introduction   
In computing, an emulator is hardware or software that **enables one computer system to behave like another computer system**. An emulator typically enables the host system to run software designed for the guest system. Usually it's used for software designer! For example, you can design an Android app in your laptop, even though you don't have any Android devices.
    - QEMU (short for Quick Emulator) is a free and open-source hosted hypervisor (virtual machine manager) that performs hardware virtualization. QEMU can simulate x86、x86_64、ARM、SPARC、SPARC64、PowerPC、PowerPC64、MIPS、m68k and SH-4 processors. It contain two modes: User mode and System mode.   
        (1) **User mode**: In this mode QEMU runs single Linux or Darwin/Mac OS X programs that were compiled for a different instruction set.  
        (2) **System mode**: In this mode QEMU emulates a **full computer system**, including peripherals. It can be used to provide virtual hosting of several virtual computers on a single computer.
* Related parts of our lab   
In this lab, we will use QEMU to simulate the hardware part and execute the gdbserver. Use Ubuntu to execute gdb and connect to gdbserver.
* Questions about the topic or our lab  
No