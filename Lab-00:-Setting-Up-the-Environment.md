# **Lab 00: Setting Up the Environment**

## Goals:

* Learn and streamline the environment building process
* Learn how to navigate Windows Server Core

## Things to know:

* [[sconfig]]
* [[powershell]]
* [[forwarder]]

## The Lab

### fw01: The firewall

Things go just as usual.
* Assign a LAN and WAN IP to the firewall
* * LAN is connected to the other computers, WAN is connected to cyber.local
* Once done, connect wks01 by assigning fw01's LAN IP to the default gateway
* go through pfsense as usual

### vwks01: the workstation
* Assign IPv4 address, default gateway, and default gateway
* Assign hostname


### ad01: The Domain Server
We are now working in server core, which changes a little bit, not alot
* In sconfig, assign IP, DNS, and default gateway
* * enter "sconfig" in CLI
* * press "8" then enter
* * things will make more sense after
* To install AD services, type in "Install-WindowsFeature AD-Domain-Servies -IncludeManagementTools"
* To install ADDS forest services, type in "Install-ADDSForest -DomainName DOMAINNAME
* * HOSTNAME can be changed to whatever you call your domain name.
* * Make sure to assign all devices to the domain once this is all over.

### mgmt01: The Management Server
* In sconfig, assign IP, DNS, and default gateway
* * If that doesn't work (this time it did) use this solution:
* * Assign IP, DNS and default gateway by "normal" method
* * Go to settings, then go to wifi then go to change adapter settings
* * right click the router / ethernet device, and click properties
* * Scroll down and double click "Ipv4 address"
* * assign as usual, then make sure to click "ok" twice.
* Add the following features on mgmt01:
* * Remote Server Administration Tools
* * Role Administration Tools
* * Adds and Adlds Tools
* * DHCP, DNS and File Services Tools
* Add domain users in Active Directory and Computers
* Create a Reverse Lookup Zone for the network (10.0.5)