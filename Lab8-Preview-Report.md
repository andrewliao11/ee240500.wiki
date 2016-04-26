# Topics
* Linux device driver
* GPIO and I²C
# Linux device driver
* Introduction   
In computing, a device driver is a computer program that operates or controls a particular type of device that is attached to a computer. A driver provides a software interface to hardware devices, enabling operating systems and other computer programs to access hardware functions without needing to know precise details of the hardware being used.   
Linux device driver can be separated into 3 type, including character device driver, block device driver, network device driver.
    - character device driver: related to keyboard, mouse, and printer.
    - block device driver: it is the fundation of file system, and it should support block device operation.
    - network device driver: support IP or TCP/IP protocal. 
* Related parts of our lab   
In this lab, we will use character device driver.   
scull (Simple Character Utility for Loading Localities) lets users view a block of memory as character. We will use scull_read() and scull_write() on Ubuntu. Then test these two operation on Nitrogen6X.

* Questions about the topic or our lab  
No
# GPIO and I²C

* Introduction   
GPIO (General Purpose Input/Output):    
GPIO is a generic pin on an integrated circuit whose behavior—including **whether it is an input or output**—is controllable by the user at run time. GPIO pins have no predefined purpose, and go unused by default.   
GPIO capabilities may include:

    - GPIO pins can be configured to be input or output
    - GPIO pins can be enabled/disabled
    - Input values are readable (typically high=1, low=0)
    - Output values are writable/readable
    - Input values can often be used as IRQs (typically for wakeup events) 
    
    I²C (Inter-Integrated Circuit), pronounced I-squared-C:   
    It is typically used for attaching lower-speed peripheral(次要的) ICs to processors and microcontrollers in short-distance. I²C is appropriate for peripherals(周邊設備) **where simplicity and low manufacturing cost are more important than speed**. 

* Related parts of our lab   
In this lab, we will learn how to use different pin in GPIO, which correpssponding to different function on Nitrogen6X.
* Questions about the topic or our lab  
No