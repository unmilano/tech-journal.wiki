# Milestone 1: Hypervisor Setup

### Goal: Install and set up our lab environment.

Simple and basic exercise. Gets us into the rhythm of things.

***

# Prerequesites

* Begin your tech journal.
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**

let's begin!

## ESXi Install
* To install EXSI on our systems we will need the following:
    * A bootable ESXI usb with the RUFUS and ESXI iso
    * A spot in the SuperMicro server rack to install from (declared in email)
* First, plug the usb into the Super
* Access your Super server in your browser using the assigned ip address (**Mine is 192.168.3.151**, this will be important for later)
<img width="931" height="639" alt="image" src="https://github.com/user-attachments/assets/134de4d5-1d64-4cde-85ec-ec5d712b5031" />

* use the iKVM (virtual machine) to boot into your server, and mash F11 to boot into the usb.
<img width="679" height="360" alt="EXSI INSTALL2" src="https://github.com/user-attachments/assets/0ae9d962-a318-4601-a024-51fae8bb8b49" />
