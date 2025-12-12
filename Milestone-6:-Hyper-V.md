# Milestone 6: Hyper-V

### Goal: Install a new hypervisor on our micro.

***

# Prerequisites

* Complete Lab 5.1.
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

***

## Installing Server 2019

made a bootable usb stick via rufus
then went into ikvm, shutdown and rebooted the current machine
and then installed windows server

<img width="702" height="522" alt="image" src="https://github.com/user-attachments/assets/222a88a9-1fd4-4ea6-af00-3b9f64f75ae8" />

### config information
dont forget to install the desktop experience - datacenter evaluation!

<img width="572" height="240" alt="image" src="https://github.com/user-attachments/assets/2476e7e8-321e-4f07-8317-61edfab6fcdf" />

when you select which windows install you want, select custom, delete the space from all partitions, then install on the drive with more space

<img width="715" height="528" alt="image" src="https://github.com/user-attachments/assets/df2b351d-167f-4899-b773-9b8d79e29d0f" />
<img width="595" height="349" alt="image" src="https://github.com/user-attachments/assets/6555d326-46f7-419c-8e59-5d02a870756b" />



## Installing Windows Admin Center

## HyperV VMs

### pFSense

### Windows 11

