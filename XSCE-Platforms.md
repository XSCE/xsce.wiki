# XSCE School Server Platforms

## Operating Systems

* CentOS 7.3 64 bit version
* Raspbian Jan 11, 2017 version on rpi2 and rpi3
* Debian 8.7 Jessie
* Fedora 18 32 bit on XO laptops

You should start with a **minimal** install of your chosen OS and read the partition scheme below.

## Hardware Platforms

Theoretically the XSCE School Server should run on any machine that can run Centos 7 or Debian.

In practice, XSCE has been tested on the following platforms and configurations.

#### NUC - Intel's Next Unit of Computing and Gigabyte Brix

Typically configured with 4 to 8 Gigabytes of RAM and 500G to 1TB of internal hard disk. Most models have a minimum of four USB ports and some have an internal wifi adapter.

- Tested with Centos 7.3 and Debian 8.7

#### OLPC XO-1.5, XO-1.75, XO-4

OLPC laptop with an external SD card of 32, 64, or 128 Gigabyte capacity and a subset of the content found on machines with more storage or with an external hard drive.

- Only Fedora 18 available.

#### Raspberry Pi 2/

1 Gigabyte of RAM with an external micro SD card of 32, 64, or 128 Gigabyte capacity.  Four USB ports allow the addition of ethernet dongles, a wifi adapter, and possibly additional storage.

- Tested with Raspbian

#### VBox VM

Virtual machines with varying configurations, especially Centos 7, often used for testing or proof of concept.

#### Other Recent Intel Computers

A number of users have successfully deployed XSCE on late model desktop and laptop computers.

## Disk Partitioning

For large disks we recommend the following partitions:

* Use standard partitioning, not LVM.
* /boot - 500M
* swap - 2G
* / - 50G
* /library - the remainder

For smaller disks and sd cards we recommend not creating a separate /library partition and reducing or eliminating swap.

Please note that installers for Fedora often put the remaining disk space into /home.  You will need to remove this partition and create /library.  This can be done through the graphical installer that comes with Fedora.

## Network Adapters

Each of the above devices may have one or more network adapters.  These may be internal ethernet, internal or external wifi, or ethernet dongles.  The role the server is able to play in the network will depend on what adapters and connections it has.

#### Sample Gateway Configurations

* WAN on internal WiFi and LAN on internal Ethernet
* WAN on internal Ethernet and LAN on internal or external WiFi as Access Point
* WAN on Ethernet dongle and LAN on internal Ethernet with optional bridged internal/external WiFi as Access Point

#### Sample Appliance Configurations

* Internal WiFi connected to an existing LAN
* Internal Ethernet connected to an existing LAN
* Ethernet dongle connected to an existing LAN
