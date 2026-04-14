# Milestone 1: Bare Metal ESXI Setup

### Goal: Install and set up our lab environment.

Simple and basic exercise. Gets us into the rhythm of things.

***

# Prerequisites

* Begin your tech journal.
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->

## EXSI Install

### Prerequistes
Similar to our install in SYS-350. We do the following before installing into the server:

* Learn your assigned IP for logging into IPMI
* Learn your credentials for logging into IPMI
* Create a bootable usb using rufus and the iso used to boot to ESXi: ```ESXI-Installer-8.0-20513097.x86_64.iso```
  * Notably in FAT32, not NTFS.
  * Common issue: installing in rufus using the iso while it's the device it's installing will always fail the install. Make sure to put the .iso in a separate folder before you install.

### Config
Press enter and accept all the screens until you get to the disk install. Always choose the smaller of the two. The leftover storage might matter for later labs.

<img width="743" height="410" alt="image" src="https://github.com/user-attachments/assets/b4669d79-dfc7-4783-9bd5-448e5798489e" />

Pick your language (in our case **US English Default**), and then choose your root password.
EXSi root password: <!-- mang0BreaksRecords. -->

<img width="730" height="486" alt="image" src="https://github.com/user-attachments/assets/2552eb89-f480-455b-bd56-13ba3871fe54" />

Continue pressing enter, accept the warning, and repartition the disk.

<img width="670" height="263" alt="image" src="https://github.com/user-attachments/assets/1aa1483b-650c-468a-807e-f6559131469e" />

Once that is complete, reboot the system!

<img width="518" height="343" alt="image" src="https://github.com/user-attachments/assets/a32504d6-2da9-48f4-b4b9-11be5492d12d" />

Once the reboot is complete and the system completely boots into ESXi, press F2 to customize the system.

<img width="782" height="564" alt="image" src="https://github.com/user-attachments/assets/9c88bd78-f5a1-447b-80cd-dbdd52a18a77" />

Login using root and your default password to begin configuration.

On this screen, navigate to **Configure Management Network**

<img width="782" height="317" alt="image" src="https://github.com/user-attachments/assets/f418510a-39a4-43ec-a6ad-feb22fe82710" />

Then configure the following IP information:

**Network Adapter** -> select vmnic1 (connected adapter)
**IPV4 Info**
* IP: **192.168.3.201**
* Subnet: **255.255.255.0**
* Default Gateway: **192.168.3.250
**DNS Configuration**
* Primary DNS: **192.168.4.4**
* Secondary DNS: **192.168.4.5**
* Hostname: super1
**Custom DNS Suffixes**
* cyber.local

Make sure to restart the network just in case anything needs to be reset!

<img width="621" height="259" alt="image" src="https://github.com/user-attachments/assets/514e4175-ae8a-4fc3-b6ce-4a68da555ea5" />

Now we can access EXSi, using the IP we just assigned!

<img width="1065" height="441" alt="image" src="https://github.com/user-attachments/assets/05a808d8-a978-4922-aad6-7eded7aa6cb8" />


## ISOs and Networking
### (Re)Creating a Datastore

**Don't forget to create another datastore if you need. This will be used to store our vms.

<img width="1542" height="648" alt="image" src="https://github.com/user-attachments/assets/c68ec7c6-8d56-4b49-9c6e-62bc735bfb9a" />
<img width="932" height="450" alt="image" src="https://github.com/user-attachments/assets/99dd4bce-f116-4b0c-97db-cf96a77c12b0" />
<img width="1022" height="166" alt="image" src="https://github.com/user-attachments/assets/151329f7-97fa-4627-9c76-238dd76250e7" />

Adding an isos folder for future use.

<img width="626" height="152" alt="image" src="https://github.com/user-attachments/assets/2cffb0f9-6de7-4503-af49-37bc77bfecc9" />
<img width="605" height="327" alt="image" src="https://github.com/user-attachments/assets/d391da87-ab34-4fc6-84cb-b0a034ebbfb5" />

### Miscellaneous Preparations

Enabling SSH to this machine for future use.
<img width="1167" height="437" alt="image" src="https://github.com/user-attachments/assets/e4d03c57-34a3-4874-8189-8f206f33bb3f" />

Uploading vyos as it is necessary for this lab.
<img width="743" height="251" alt="image" src="https://github.com/user-attachments/assets/28de2df2-6b28-43fe-83af-9d1517220a43" />

### Networking and Cabling

Adding a virtual switch; don't forget to remove the uplink
<img width="822" height="364" alt="image" src="https://github.com/user-attachments/assets/7d8ef0e8-bd30-431f-b349-931e8adabc11" />

Adding a port group; connect to 480-WAN

<img width="490" height="309" alt="image" src="https://github.com/user-attachments/assets/46bb01ae-a01f-45d7-834d-7f77fc1a3aaf" />


## 480-FW
### Installing Vyos
Creating the VM for the firewall in our exsi interface.

<img width="946" height="598" alt="image" src="https://github.com/user-attachments/assets/126863f1-f173-4d7e-ade3-1ce8a383e9d6" />
<img width="958" height="601" alt="image" src="https://github.com/user-attachments/assets/cc8696a0-93c6-419a-992b-c77a2f51d255" />
<img width="953" height="600" alt="image" src="https://github.com/user-attachments/assets/a178ce3e-e9eb-4fa7-863d-8e643373a493" />

Vyos VM Settings:

* 1 CPU
* 2048 MB RAM
* 16 GB HDD
* Thinly Provisioned
* VMWare Paravirtual
* 2 Network Adapters on cyber.local
* vyos ISO in CD drive, don't forget to select **Connect at power on**

<img width="939" height="601" alt="image" src="https://github.com/user-attachments/assets/ffc45a74-834a-4d62-a7a4-0054c5e2f884" />
<img width="657" height="390" alt="image" src="https://github.com/user-attachments/assets/775ff4ff-3ee4-42f5-9267-bfd6cd42876d" />

### Configuration

After logging into vyos, execute the following:

```
vyos@vyos:~$install image

yes (would you like to continue?)
auto (Partition [Auto/Parted/Skip])
sda (Install the image on [sda])
yes (Continue? [yes/no])
auto (How big of a root partition should i create?)
auto (what would you like to name this image? [1.4-rolling-2023....])
auto (which one should i copy to sda? (/opt/vyatta/etc/config/config.boot)
type in vyos password (admin)
sda (which drive should GRUB modify the partition for?)

vyos@vyos:~$reboot
y (would you like to reboot?)
```

Configuring IP and Networking Information

* Delete the current interface's networking info

```
~$configure
#delete interfaces ethernet eth0 hw-id
#delete interfaces ethernet eth1 hw-id
#commit
#save
```

Set DNS and DHCP for current network (cyber.local)
```
~$configure
#set interfaces ethernet eth0 address dhcp
#set service ssh listen-address 0.0.0.0
#commit
#save
```

Set the disk drive to host device

<img width="735" height="362" alt="image" src="https://github.com/user-attachments/assets/a5fec544-7257-49cf-b242-4ec0246c795f" />

Create a snapshot for the VM

<img width="473" height="441" alt="image" src="https://github.com/user-attachments/assets/a179d445-b808-4890-a266-bb3d11d21afe" />

Set the network interfaces to the ones in the network assignments
```
$configure
#delete interfaces ethernet eth0 address dhcp
#set interfaces ethernet eth0 address 192.168.3.11/24
#set interfaces ethernet eth1 address 10.0.17.2/24
#commit
#save
```

Set other miscellaneous networking information (static route, descriptions, DNS, etc)
```
$configure
#set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
#set interfaces ethernet eth0 description CYBERLAB
#set interfaces ethernet eth1 description 480-WAN
#set system name-server 192.168.4.4
#set system name-server 192.168.4.5
#set service dns forwarding listen-address 10.0.17.2
#set service dns forwarding allow-from 10.0.17.0/24
#set service dns forwarding system
#set nat source rule 10 source address 10.0.17.0/24
#set nat source rule 10 outbound-interface eth0
#set nat source rule 10 translation address masquerade
#set system host-name 480-fw
#commit
#save
```

## Xubuntu
### Creating the Xubuntu VM
Go into Virtual Machines, then select Create / Register VM, then select the following:

* Creation Type: Create a new virtual machine
* Name & Guest OS: EXSi 8.0 Compatibility, Linux, and Ubuntu Linux (64-Bit)
* Select Storage: Smaller of the two, or whichever has vms already installed in it
* Customize Settings: 2 CPU, 3GB RAM, 30GB HDD, Thinly Provisioned, VM Network Adapter, xubuntu iso
* Complete!

<img width="944" height="601" alt="image" src="https://github.com/user-attachments/assets/075a975e-065f-4df0-bc88-5467532457d3" />
<img width="1008" height="670" alt="image" src="https://github.com/user-attachments/assets/bc26bd4a-e878-4092-a28f-6b72535b7bfd" />

When going through Xubuntu installation: make sure to do the **minimal installation**.

* Name: Anthony
* Hostname: xubuntu-wan

Also executed this script: [xubuntu script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)

Created Base Snapshot before all configuration:
<img width="1038" height="499" alt="image" src="https://github.com/user-attachments/assets/44ee1df3-8491-498a-b1ff-29e4e1899cab" />

### Configuring to demonstrate test case

Created xubuntu-wan admin user:

```


```

Networking Configurations:
**Make sure to set to 480-WAN for your network adapter in the xubuntu machine before starting anything**

<img width="626" height="554" alt="image" src="https://github.com/user-attachments/assets/5055161b-f731-43c4-9635-c3de64f0e980" />
