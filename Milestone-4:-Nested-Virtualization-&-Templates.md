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

## DNS Entries on Domain Controller

## ESXi Auto-Start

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