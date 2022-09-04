# **Lab 1: Environment Setup**

## Goals:

* Become familiar with your lab environment
* Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
* Configure a single Windows 10 Workstation to communicate with the Internet

## Things to know:

* [[PfSense]]
* [[Virtual Machine]]
* [[WAN]]
* [[LAN]]

## Environment Setup

### Step 1: Firewall 

The important things for setting up PFSense in the fw01 VM are as follows:

* Setting up your WAN Interface

> * In the home page,Select 1 again to pick the WAN interface
> * Do not use DHCP for the WAN IPv4 address
> * You are using a 24 bit subnet mask
> * For the WAN, your upstream gateway is 10.0.17.2
> * Use the gateway as your IPv4 name server as well
> * We will not be using IPv6, respond no when asked about DHCP.
> * Press <ENTER> to bypass IPv6 configuration
> * When asked about HTTP for the GUI, respond no (we want to use secure https)


* Setting up your LAN Interface

> * Select 2 to pick the LAN interface
> * We are not using DHCP
> * Your LAN IP Address is 10.0.5.2.  This is the same for every student.
> * You are using a 24 bit subnet mask
> * You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
> * No DHCP
> * Press <ENTER> to bypass IPv6 configuration
> * Do not enable a LAN DHCP Server
> * Do not revert to HTTP

### Step 2: Windows

* 