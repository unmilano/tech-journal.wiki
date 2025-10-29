# Milestone 3: Additional Networks & Services

### Goal: Build out more of our lab to give depth and infrastructure.


***

# Prerequisites

* Complete Lab 2.
* Create Snapshots of all VMs for a safety net for this milestone (we do not want to do milestone 2 again)
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **root** password: <!-- 1.Cyber.Local!! -->
    * MGMT user: **champuser** password: <!-- password -->
    * Domain Admin user: **admin** password: <!-- mang0BreaksRecords. -->
         * Domain User: **deployer** password: <!-- 1.Cyber.Local!! -->
         * Domain Admin: **anthony-adm** password: <!-- mang0BreaksRecords. -->
    * vCenter local user: administrator@vsphere.local password: <!-- 1.Cyber.Local!! -->
 
let's begin!

## Adding DMZ and MGMT networks to host

Connecting new adapters to networks:
* In exsi, go to networking, then port groups, then add
    * add two port groups, 350-mgmt, and 350-dmz
    * create a vswitch for each group **(DO NOT DISABLE INTERFACES)**
    * MGMT is vmnic3, DMZ is vmnic2
<img width="996" height="226" alt="image" src="https://github.com/user-attachments/assets/41ab103c-7426-469a-9f58-d380a5a6af3c" />

Adding subnets/network addresses, and assigning IPs to new interfaces

* in pfsense machine, assign the network to the network adapter in the VM's settings
<img width="440" height="184" alt="image" src="https://github.com/user-attachments/assets/501dde98-8a83-4912-8e23-ab328d034b9c" />

* DMZ -> 10.0.18.0/24 subnet
* MGMT -> 10.0.19.0/24 subnet
<img width="800" height="466" alt="image" src="https://github.com/user-attachments/assets/9c178d68-6418-4f02-8573-3943c59fb8df" />



## Creating web01-anthony VM



## Creating Backup01-anthony Server



## Configuring Firewall Settings



Deliverable 1: I. Record a video that shows the following:

### Networks
* Web01 has an IP on DMZ and can ping the Internet
* Backup01 and MGMT01 have IPs on MGMT and can ping the Internet
### Firewall settings
* Use pings to show DMZ can't connect to LAN/MGMT servers
* Use curl or browser to show MGMT can get to web01 webpage

## Reflections

***

## Things I messed up
* When configuring network, accidentally assigned freeman network, and 350-internal to eachother instead of the right spot (resolved, use mac addresses, not vmx# to define the network interface.
<img width="489" height="555" alt="image" src="https://github.com/user-attachments/assets/ce68c33e-a05f-4ba6-a66a-6d4d8d813746" />
