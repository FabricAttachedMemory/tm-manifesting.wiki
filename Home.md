#### TM-Manifesting API

 Tm-manifesting is a Linux application that provides automated mechanism of creating Debian based filesystem images and configuration automation for the PXE/TFTP server configuration to enable network booting of a single or a multi-node cluster.

#### Usecase and problem Manifesting tries to solve

A primary usecase for tm-manifesting is to boot [[MDC (Memory Driven Computing)|https://news.hpe.com/memory-driven-computing-explained/]] systems that has the following problems to consider in attempt to boot it with Linux OS:

 * No Hard Drive - only RAM. Thus, a standard Debian ISO would not work. Installer must learn how to stay in memory and not mount itself to HDD.

 * MDC system might be located miles away from a user. Thus, Network Booting is the primary way of booting a system.

 * MDC system is a cluster of nodes (N >= 1). Thus, an automation mechanism is needed to enable an easier way of building many images and boot many nodes at once.

 Manifesting was created to solve those problems. It can generate two types of images: [[CPIO|https://en.wikipedia.org/wiki/Cpio]] and [[ESP(or EFI partition)|https://wiki.archlinux.org/index.php/EFI_System_Partition]], with a free bonus raw "chroot" environment for troubleshoot and testing (and whoknows what else).


#### Architecture Overview

 This page describes a high level of Manifesting mechanism and its concepts. Most of this concepts are berried behind setup process and Manifesting config file, thus, users doesn't directly deal with it. 

One of the main responsibilities for the Manifesting Server is to provide sufficient infrastructure on the server for the nodes being able to pick up images to boot. With that, a series of [networking and environment](https://github.hpe.com/hpelinux/manifesting/wiki/1.1.-Server-and-Client-Side-configurations) configurations comes in place.
The Concepts and Technology that we are using to boot a node:

 - Dynamic Host Configuration Protocol ([DHCP](https://technet.microsoft.com/en-us/library/dd145320(v=ws.10).aspx))
 - [Dnsmasq](https://wiki.debian.org/HowTo/dnsmasq) to configure DHCP server.
 - Trivial File Transfer Protocol ([tftp](https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol)), which is a subset configuration of DHCP configuration.
 - Preboot eXecution Environment ([PXE](https://en.wikipedia.org/wiki/Preboot_Execution_Environment)), which is another configuration line of DHCP protocol cfg (just like tftp). 
 - Unified Extensible Firmware Interface (UEFI) and .efi boot file.
 - Firewalls and IPtables.
 - [Grub](https://www.gnu.org/software/grub/)

---
###### DHCP \ DNS

Even though we are touching several pieces of the networking configuration, it all boils down to one or two config files that are managed by DNSmasq. So, first step is to configure TFTP. That will allow server to share files to outside world. When **node** (or any machine) is  booting, one of the **first things** it does is using Network Interface Controller ([NIC)](https://en.wikipedia.org/wiki/Network_interface_controller) **to broadcast** (dhcp) messages on the network, one of which is **"Who Am I?"**. With that, client hopes for response from any **DHCP Server** out there in the open **to respond** with an **IP address** to assign to the requester (client\node...). When **nodes** satisfies "Who am I?" request, it will **ask** responded DHCP Server bunch of other questions, one of which is **"Where is TFTP?"** (or something along those lines). This is where DHCP Server (or Manifesting in our case) will tell where exactly on its system to look for files (or images in our case). 
 
It is **important** to note, that there will be a **race condition** on the network with **many DHCP server**. Thus, whoever **first** will **respond** to "Who am I?" will be **serving the client**. That is a **problem** for our needs, since we **cant** directly control or **guarantee** that Manifesting Server will **respond to Nodes'** requests **before other** potential **DHCP** servers out there. We **solved** that **with Firewall rules** (more on that below, in "Firewall Rules to isolate Manifesting from outside world." section) which are running only when Manifesting is running, and get reset on Manifesting Server shutdown.

Believe it or not, it is just one line in dnsmasq config file that configures TFTP:

    tftp-root=/var/lib/tmms/tftp 

Full configuration of networking piece (including dnsmasq config) can be found under "[Networking Configuration In Depth](https://github.hpe.com/hpelinux/manifesting/wiki/1.0.1-Networking-Configuration-in-depth)" section.

---
###### DNSmasq

 DNSmasq is lightweight, but very powerful "framework" to provide DHCP server capabilities to the local network. The choice for dnsmasq over full blown DHCP server is justified by its "simplicity" over another. It is a bit easier to work with and configure. It also helps us focus on what we need from DHCP server (TFTP\PXE) and ignore other hundred lines of configuration to get the server going. 

 Thus, Manifesting generating a dnsmasq config files which sets domain, interface (eth0), ip range from which to assign to the nodes, tftp location. The decisions on various filed of this config is made based of the "[tmms](https://github.hpe.com/hpelinux/manifesting/blob/master/tmms)" config file that is needed for Manifesting to start. So, ideally, user need\suppose to configure only one config file "tmms", which will help Manifesting to make decisions in various areas of the setup process.

 In the end, dnsmasq boils down to a (relatively) simple config file used to configure DNS server.

---
###### TFTP\PXE

 TFTP is a simpler (and less capable) form of FTP. PXE, on the other hand, is an interface of the TFTP that allows booting hardware over the network. Both TFTP and PXE are "subsets" of DHCP server (dnsmasq) protocol. Thus, as you might have guessed already, both are config lines of the dnsmasq config file. 
#### TODO: how does PXE configured with dnsmasq?

##### How does Nodes get booted over the network

#### TODO: Describe how nodes get booted - filesystem image, initrd, .efi file - the VOODOO of the nodes. 

---
###### "Firewall Rules to isolate Manifesting from outside world."


#### References:
  - [[More on CPIO, ramfs, rootfs and initramfs to help understand why you need it to boot over network.|https://www.kernel.org/doc/Documentation/filesystems/ramfs-rootfs-initramfs.txt]]
  - [What is network booting (PXE)](http://www.howtogeek.com/57601/what-is-network-booting-pxe-and-how-can-you-use-it/)