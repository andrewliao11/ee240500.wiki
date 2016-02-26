## Topics
* Cross-compiler tool chains
* CMake   

## Cross-compiler tool chains
* **Introduction**   
A cross compiler is a compiler capable of creating executable code for a platform other than the one on which the compiler is running. 
Sometimes, for some reasons, we need to execute the file in many different platforms. Here we need a cross-compiler to compile for multiple platforms from one machine. For example, in paravirtualization(準虛擬化) one machine runs many operating systems, and a cross compiler could generate an executable for each of them from one main source. 
* **Related parts of our labs**   
It's apparent that compiling a program in a desktop is much faster than in embedded board, in our case is x86 compared to ARM board. So we need a compiler producing executable file in ARM instruction set.
* **Questions about the topic or our lab**   


## CMake
* **Introduction**   
CMake is a **cross-platform** free and open-source software, which is written in C/C++. It manages the building  process of software using a **compiler-independent** method. Namely, CMake generates native makefiles and workspaces that can be used in the compiler environment of your choice.   
One of the advantages of Cmake is that CMake can handle in-place(適當的位置) and out-of-place(不適當的位置) builds, enabling several builds from the same source tree and cross-compilation. The ability to build a directory tree outside the source tree is a key feature, ensuring that if a build directory is removed, the source files remain unaffected.
* **Related parts of our labs**


**reference**   
[cross-compiler](https://en.wikipedia.org/wiki/Cross_compiler)   
[cmake](https://en.wikipedia.org/wiki/CMake)