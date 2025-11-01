# Milestone 4: Nested Virtualization & Templates

### Goal: Learn and apply concepts and configurations of Nested Virtualization & Templates in our own lab.


***

# Prerequisites

* Complete Lab 3.
* Create Snapshots of all VMs for a safety net for this milestone (we do not want to do milestone 3 again)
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
    * BACKUP/WEB user: **anthony** password: <!-- password -->

let's begin!

# Nested Virtualization

Create DNS and PTR records for the following systems


## DNS Entries on Domain Controller
Create DNS and PTR Records for the following systems
* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40
<img width="920" height="485" alt="image" src="https://github.com/user-attachments/assets/cc072c2a-2594-436a-ab9a-8ebb8c0d3e49" />
<img width="917" height="494" alt="image" src="https://github.com/user-attachments/assets/9f87637f-a9c5-49e6-a252-e2d4a256b823" />

Deliverable 1. Provide a screenshot showing the A records for nested 1-3 similar to the one below.
<img width="907" height="432" alt="image" src="https://github.com/user-attachments/assets/4498f53b-24d4-49f9-a0a9-b293280dd98e" />


## ESXi Auto-Start
Using the 
## ESXi Virtual Applicances

### Adding Nested 1, 2, and 3 to sys350 Datacenter

# Templates

## Configure DHCP on AD or pfSense

## Create new VM for templating

### Create the VM we’ll be using to make into a template in your vCenter (not on the nested ESXi VMs for this, more on those later)

## Conversion of VM to template

### Create New VM from Template

## Create 2nd New VM -> Template -> Cloned VM

***

## Reflections

## Misc
* forgot to run as administrator using powershell, caused this issue
<img width="1033" height="313" alt="image" src="https://github.com/user-attachments/assets/f5cfb078-9ffc-474b-868b-e6ff3387c2b6" />
