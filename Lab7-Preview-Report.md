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


* Questions about the topic or our lab

# System emulator (e.g., QEMU)

* Introduction   

* Related parts of our lab   


* Questions about the topic or our lab