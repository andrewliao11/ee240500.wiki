## Topics
* Network file systems
* DHCP

## Network file systems
* **Introduction**   
Network File System(aka NFS) is a distributed file system protocol, which can allow user to access the file system through the network just like it is on your local device.  The user's device needs to have NFS client, while the other device needs to have NFS server.   
Using NFS, the user can mount all or a portion of a file system 
(which is a portion of the hierarchical tree).
* **Related parts of our labs**   
In this lab, we should install the NFS server on our PC? and use it as the root file system of  Nitrogen6X.
* **Questions about the topic or our lab**   
I just wonder that  the dropbox folder in our local devices(which will sync with the cloud when network connected) is kind of network file system?

## DHCP
* **Introduction**   
DHCP is the abbreviation of Dynamic Host Configuration Protocol. 
The DHCP is a network protocol used on IP network for dynamically distributing network configuration parameters, such as IP addresses for interfaces and services, which is very convenient because not everyone is an expert in network configuration. 
* **Related parts of our labs**   
In this lab, network is the key component! The server must recognize if the coming IPs(devices) is the legal users. And the IP of the board is given from DHCP.



**reference**   
[Network File System on wiki](https://en.wikipedia.org/wiki/Network_File_System)   
[Network File System (NFS) ](http://searchenterprisedesktop.techtarget.com/definition/Network-File-System)   
[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol)