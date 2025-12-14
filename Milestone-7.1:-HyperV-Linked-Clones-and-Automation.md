# Milestone 7:  - HyperV - Linked Clones and Automation

### Goal: Create a handful of commands to automate the process of cloning machines in hyper-V.

***

# Prerequisites

* Complete Lab 6.
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * HyperV user: **Administrator** pass <!-- mang0BreaksRecords. -->
    * Windows user: **Administrator** pass <!-- mang0BreaksRecords. -->
    * pfsense webconfig: default credentials

let's begin!

***

## Parent Disk

create a ubuntu virtual machine, and prepare it for cloning.
* HyperV-WAN
* 2GB Ram, 2CPU
* Disable Secure Root

When installing go through defaults, should look like this once done with wizard, continue until complete
<img width="708" height="520" alt="image" src="https://github.com/user-attachments/assets/fc775076-8e2a-4596-89da-212e05931a6b" />

set hostname: ubuntu-super1
added user: anthony pass: <!-- mang0BreaksRecords. -->

Install is complete! Here is the ubuntu homepage in hyper v

<img width="1062" height="607" alt="image" src="https://github.com/user-attachments/assets/d244f27a-9f65-4d90-b6f9-c82a4df0fe43" />

Completely executed the code in this [this github file](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) to prepare the machine for automation and cloning

Created checkpoint for base ubuntu vm for cloning
<img width="777" height="574" alt="image" src="https://github.com/user-attachments/assets/245cd92b-a9a8-4c62-a41d-062e40f5acc6" />

Deliverable 1.  Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions. Provide a screenshot similar to the one below.

<img width="716" height="696" alt="image" src="https://github.com/user-attachments/assets/39e72e80-5a49-47fd-845b-795efc123428" />


## Child Disk

to create a difference disk for sonofubuntu:
* go into hyperV, then click new > hard disk
* format in vhdx
* differencing virtual disk
* name the file, and declare location
* when configuring the disk, choose the original virtual disk file that is the "parent" of the new child disk

should look like this in the summary
<img width="757" height="415" alt="image" src="https://github.com/user-attachments/assets/4b83c208-5125-4fef-966e-7d8be6c82ceb" />

Deliverable 2. Provide a screenshot that shows ‘sonofubuntu’ running as well as the very tiny difference disk attributes similar to the screenshot in the lab.

<img width="712" height="718" alt="image" src="https://github.com/user-attachments/assets/43d1cfc1-f0f1-44a6-94f5-c4b95a4f4db7" />

## Automation

Use the documentation on HyperV commands in powershell to help with these next deliverables. 

https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/powershell

Deliverables 3-6. Provide screenshots of using powershell commands to:

**3\. Stop sonofubuntu**

<img width="732" height="176" alt="image" src="https://github.com/user-attachments/assets/c6e763ca-b9ca-40cd-bdc4-9b10e685fe92" />

**4\. Take a checkpoint of sunofubuntu called snapshot1**

<img width="1043" height="406" alt="image" src="https://github.com/user-attachments/assets/d5ee54ca-6d12-4d42-ad85-b14738553182" />

**5\. Start sonofubuntu**

<img width="725" height="295" alt="image" src="https://github.com/user-attachments/assets/836b74da-9f35-4a19-a791-1119f6de8f86" />

**6\. Switch sonofubuntu to another network**

<img width="859" height="223" alt="image" src="https://github.com/user-attachments/assets/0a759e54-082b-4c9b-8492-0dd764b7f4e7" />


Deliverable 7.  Create a new Base VM using an OS that is not Ubuntu.
Research & write a script to automate the creation of a Linked Clone of your new OS base image using Powershell. Provide a screenshot of your successful script/command(s) and a screenshot of your running OS and the virtual properties of your child disk.

<img width="948" height="510" alt="image" src="https://github.com/user-attachments/assets/d1a5c369-d6f1-4b21-b079-3d3beb7aba8d" />


***

## Reflection
* Definitely felt a lot easier managing all of the commands in powershell. I think a combination of knowing the commands and the commands feeling easier to navigate were very helpful, and how specific each command was as to describing it's own function, like get-vm, and start-vm. If i had the choice I would hedge all my skills in powershell. This was very fun.
