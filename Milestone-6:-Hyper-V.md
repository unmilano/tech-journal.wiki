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

when you select which windows install you want, select custom, delete the space from all partitions, then install on the drive with more space. Once you click next, it will start installing

<img width="715" height="528" alt="image" src="https://github.com/user-attachments/assets/df2b351d-167f-4899-b773-9b8d79e29d0f" />
<img width="595" height="349" alt="image" src="https://github.com/user-attachments/assets/6555d326-46f7-419c-8e59-5d02a870756b" />

once the install is done, you will set the password for the admin account.
* windows server user: administrator
* windows server password: <!-- mang0BreaksRecords. -->

<img width="743" height="335" alt="image" src="https://github.com/user-attachments/assets/acd6cc1a-8e72-4d6a-9ae5-6f76040a43ac" />

then set the networking information to the default cyber.local config for hypervisor managers.

<img width="430" height="467" alt="image" src="https://github.com/user-attachments/assets/3a19039f-de66-4e27-8b05-0bcf6e496e05" />

then we will install hyper-v on the server.
go into server manager, add roles and features, click hyper-v, the click through defaults, and install
* selected eth7 as physical port for vms

<img width="1024" height="535" alt="image" src="https://github.com/user-attachments/assets/726fe543-cb29-448e-a736-e456797f4fca" />

Now that we have a hyper-v manager, we are going to do the following
creating two vswitches, HyperV-Wan and LAN-Internal
Don't Forget to enable RDP
For the wan:
* set to external network
* set to the proper port (will need to do digging in device manager, and in Ethernet settings)
should look like this

<img width="1032" height="759" alt="image" src="https://github.com/user-attachments/assets/184a526f-4d94-4b2c-8b51-f550d2c4d0db" />

For LAN-Internal
* set as internal network

<img width="906" height="717" alt="image" src="https://github.com/user-attachments/assets/bfa2f53a-5861-419e-952a-9a954d01293b" />

when everything is said and done it should look like this
<img width="429" height="243" alt="image" src="https://github.com/user-attachments/assets/53e85966-8ef7-4299-9880-131741378c6a" />

Deliverable 1.  Provide a screenshot similar to the one in the lab.

<img width="566" height="485" alt="image" src="https://github.com/user-attachments/assets/70012d1a-c413-4237-b88c-0b4102eeff30" />

## Installing Windows Admin Center

Going into google chrome, type in **https://aka.ms/WACDownload**, then download the windows admin center installer.
<img width="1049" height="426" alt="image" src="https://github.com/user-attachments/assets/c589e851-4999-4084-bd01-ac9b4254fedc" />

when going through the installer, choose defaults except the following:
* express install
* self signed cert
* notify available updates
* required diagnostic data

once it's installed, it should be available through localhost port 6600 via https. Try 6516 as well as it is stated in the lab.
* The real url to access is https://super1
* The login credentials are **the same** as an existing local admin

<img width="1000" height="504" alt="image" src="https://github.com/user-attachments/assets/ddf37b76-6509-4f75-bc8b-2ca4fc3ea407" />

### Installing Virtual Machines Extension and Switch Extension
Connect to the host you want to install the extensions to (double click)
* it should look like this

<img width="1054" height="765" alt="image" src="https://github.com/user-attachments/assets/b59fcbbe-e5e2-414d-aba3-d97920c5de2f" />

go to settings (top right hand corner > extensions
find the desired extensions in the "available" list, then click install
* in my case, it was already installed!
<img width="986" height="674" alt="image" src="https://github.com/user-attachments/assets/780016fc-b7c2-45e8-adbb-c557c1753d58" />

Deliverable 2.  Provide a screenshot similar to the one in the lab that illustrates that you have installed WAC and the extensions.
<img width="347" height="708" alt="image" src="https://github.com/user-attachments/assets/eddc0b6c-f0b8-4a00-836d-dbf5005c8367" />

## HyperV VMs

### pFSense

you can find any vms going to **rackstation2.cyber.local** in a browser and using your cyber.local credentials to sign in. 
<img width="1006" height="518" alt="image" src="https://github.com/user-attachments/assets/06c527cb-5ad0-4e21-abfe-b54b4cd81509" />

to install:
* in hyperV manager, click new > virtual machine

<img width="963" height="299" alt="image" src="https://github.com/user-attachments/assets/8928c066-73ec-49fd-9416-d7ccee1514d5" />

* then do the following (if not specified, do defaults)
* declare hostname
* declare generation (I am doing generation 1 for all installs unless specified otherwise)
* declare memory (I am doing 16gb of RAM unless specified otherwise), in this case it was 8gb
* declare network adapter (typically LAN-INTERNAL)
* set hard disk to 50gb
* click install operating system from bootable cd/dvd-rom, then choose your iso from the folder of your choosing
* to add any other network adapters, go to settings under the hostname in the actions section on the right, click settings, then add new hardware in the hardware section.

<img width="735" height="621" alt="image" src="https://github.com/user-attachments/assets/9636d458-7b0e-484c-a267-162ff93480f8" />

similar business with windows 11.
* generation 2
* 2 vCPU
* Disable secure boot
* enable TPM
* 4gb ram (im setting this to 8)

<img width="737" height="586" alt="image" src="https://github.com/user-attachments/assets/3192573f-c9e0-4232-bb58-2ea42ab05db2" />

** I am currently on disabling secure boot and enabling TPM on this machine. havn't done any work in pfsense yet **

### Windows 11

configured pfsense to the following:
domain name: anthony.local
WAN IP: 192.168.3.11
LAN IP: 10.0.17.2
Default Gateway: 192.168.3.250


configured windows 11 to the following
added user: **administrator** pass: <!-- mang0BreaksRecords.-->
added both freeman DNS's to local machine: 192.168.4.4, 192.168.4.5

Deliverable 3.  Provide a screenshot that shows your Windows 11 Host pinging google.com via the gateway (The Internal network interface for your firewall).  Note the 10.0.17.x address of the Windows 11 host. The pfSense system should be providing dhcp!

<img width="1012" height="724" alt="image" src="https://github.com/user-attachments/assets/acda3c7e-94c8-4e3a-886b-0f6681b1367c" />
