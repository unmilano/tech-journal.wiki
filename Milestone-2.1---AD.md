# Milestone 2.1: AD

### Goal: Install and set up a sysprepped windows server 19 baseline.

***

# Prerequisites

* Complete Lab 1.
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Installing Windows Server 2019
Similar to installing xubnutu, we will be doing the following:

Installing the VM to the ESXI host
* Don't forget to **not** enable windows virtualization based security
<img width="692" height="455" alt="image" src="https://github.com/user-attachments/assets/bc613e02-b4c5-4c4d-83ab-bd7a350f0eaa" />



Configuring the VM hardware settings
* Should look like this (2 CPUs, 4GB RAM, 90 GB HDD, on the VM Network, with the ISO in the Disk drive)
<img width="694" height="501" alt="image" src="https://github.com/user-attachments/assets/eb2786e7-5983-4f5f-b761-3f208c438ef3" />



Preliminary Configurations in Windows Server
Unless specified otherwise, all selections will be defaults.

Select standard evaluation
<img width="712" height="531" alt="image" src="https://github.com/user-attachments/assets/846edd0e-8d8b-4193-bf19-bd40c1a8ae2f" />

Select Custom:

<img width="698" height="552" alt="image" src="https://github.com/user-attachments/assets/4d1c6ba0-7280-4a58-9a5e-eec42354fc21" />

Set admin password:
User: Administrator Pass: <!--mang0BreaksRecords.-->

### Install VMware tools
In the host console, click the cog in the top right -> guest OS -> install vmware tools, this mounts to VM, then run in OS.
In most cases the typical selection is fine. 

## Configuring Windows Server 2019

Network Config
* Open Powershell, enter ‘sconfig’
* Select 5: Change to manual windows updates
* Select 9: Change timezone to Eastern
* Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)

Should look like this once complete. Always check to install updates before going forward from here.

<img width="856" height="458" alt="image" src="https://github.com/user-attachments/assets/f5a5d674-0093-434d-b65d-5c64a1ab0b83" />

### Sysprep
Use these commands from here in powershell to sysprep the vm.
[Windows Server 2019 Sysprep](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1)


Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI
Before snapshotting, double check to make sure that your Server19 VM has no MAC address in ESXI
If it does, edit the VM settings, remove network adapter, and readd
Edit VM settings and change CDROM to Host Device (it can remain ‘connected’)
Make sure you’re VM is powered off and take a snapshot, name it ‘Base’

### Windows Server Config