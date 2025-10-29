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
    * DMZ -> 10.0.18.0/24 subnet
    * MGMT -> 10.0.19.0/24 subnet
<img width="912" height="135" alt="image" src="https://github.com/user-attachments/assets/483ff0e9-0e6b-4779-bc36-2f6c3c18f2c8" />



## Creating web01-anthony VM

Same process as making other vms
* define name and OS of VM
<img width="661" height="274" alt="image" src="https://github.com/user-attachments/assets/62f44e22-0ec4-4b0f-9cc3-542862e8b510" />

* place in datastore where all vms go (in our case, datastore 2)
<img width="673" height="169" alt="image" src="https://github.com/user-attachments/assets/12d52e1d-91eb-4101-ae0b-f2b2f66d659f" />

* Set hardware settings to same/similar settings to mgmt01 (THIN PROVISIONED)
<img width="662" height="458" alt="image" src="https://github.com/user-attachments/assets/0845ac04-eb0d-4aea-b002-1e332e4f9cd2" />

### Configuration



## Creating Backup01-anthony Server



### Configuration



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
