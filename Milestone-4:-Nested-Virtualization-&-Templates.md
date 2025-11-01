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
Create DNS and PTR Records for the following systems
* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40
<img width="920" height="485" alt="image" src="https://github.com/user-attachments/assets/cc072c2a-2594-436a-ab9a-8ebb8c0d3e49" />
<img width="917" height="494" alt="image" src="https://github.com/user-attachments/assets/9f87637f-a9c5-49e6-a252-e2d4a256b823" />

Deliverable 1. Provide a screenshot showing the A records for nested 1-3 similar to the one below.
<img width="907" height="432" alt="image" src="https://github.com/user-attachments/assets/4498f53b-24d4-49f9-a0a9-b293280dd98e" />


## ESXi Auto-Start
Using the ESXi web console, make sure that pf, mgmt1, ad and vCenter autostart in that order
* Under "actions" in the VMs - enable autostart in the order listed: PF, MGMT, AD, and vCenter
<img width="933" height="684" alt="image" src="https://github.com/user-attachments/assets/6d7631a9-8ce2-4223-9622-d0e921602c4e" />

<img width="789" height="284" alt="image" src="https://github.com/user-attachments/assets/fd218490-32f4-49c5-9702-f37d699d3af0" />

## ESXi Virtual Appliances
Installing ESXi appliance
* Download nested_ESXi8..._.ova-dl
* Upload to datashare that stores ISOs
<img width="1202" height="552" alt="image" src="https://github.com/user-attachments/assets/ad665272-014b-4956-ab91-06874c7d0d11" />

Deploying OVF Template

* Download OVA locally on mgmt to use on install
    * if blocked, enable popups in browser
<img width="1250" height="553" alt="image" src="https://github.com/user-attachments/assets/2ca14c92-6d08-4e59-be1b-60ccece4171a" />

* In vCenter Server, go to SYS-350, then actions, then Deploy OVF Template
<img width="760" height="303" alt="image" src="https://github.com/user-attachments/assets/51dd474b-7fbb-435c-a093-9a7f752e00d7" />

* Place in SYS-350, name nested1
<img width="1113" height="537" alt="image" src="https://github.com/user-attachments/assets/c9d6f25b-116f-4cc8-b213-2a4e18ea76a6" />

* assign super as compute resource
<img width="1129" height="527" alt="image" src="https://github.com/user-attachments/assets/1e4c04db-72ba-44bd-bbde-dc99e7d55d14" />

* click through defaults
* When selecting storage, select the datastore with all other VMs installed (datastore2), thin provision, and tie to 350-internal network
<img width="1129" height="520" alt="image" src="https://github.com/user-attachments/assets/5a51aac0-74ac-435d-9b03-8311e3e63b66" />
<img width="1129" height="519" alt="image" src="https://github.com/user-attachments/assets/46b0ee14-3321-4aa9-889d-df3ca81d1eb1" />

* Network Config should look like this, do two more times for nested 2 and 3, only changing IP to match dns records we just created
    * New root user for all nested machines user: **root** password: <!-- VMware1! -->
<img width="804" height="518" alt="image" src="https://github.com/user-attachments/assets/24d43a56-8dc4-444d-877c-0fc9184aa7bc" />

* Change the vSwitch settings for 350-internal to allow for promiscuous mode and forged transmits to be overridden and accepted.
    * this is done in ESXI, not vCenter Server, unless you have the correct permissions.
<img width="861" height="524" alt="image" src="https://github.com/user-attachments/assets/f49a09ea-2922-48d9-8975-2e6b00d0724e" />

### Adding Nested 1, 2, and 3 to sys350 Datacenter

* After installing the hypervisors, configure network information (use content created when making machine)
* To add hypervisors to datacenter:
    * Right click sys-350, then click add host
<img width="440" height="170" alt="image" src="https://github.com/user-attachments/assets/8787ee67-e16f-4e8e-ab56-38e353fda374" />

* declare hostname
<img width="1115" height="542" alt="image" src="https://github.com/user-attachments/assets/968078cf-32d7-4c3f-8d94-e50d91b5ee00" />

* log in using root creditials, then verify certificate
<img width="1117" height="545" alt="image" src="https://github.com/user-attachments/assets/f0d8d855-82e6-48ed-94b5-57db347c86b6" />

* go through defaults and you'll be good to go!
<img width="1092" height="536" alt="image" src="https://github.com/user-attachments/assets/38d0f805-7be5-45b5-b3ad-bd744dd9ec49" />


Deliverable 2.  Provide a screenshot that shows your 4 hypervisors (the nested ones are virtual)

<img width="372" height="208" alt="image" src="https://github.com/user-attachments/assets/e326899a-21df-4bc6-b44f-95413b9943b3" />

# Templates

## Configure DHCP on AD or pfSense

### Install (in windows server 2019)
* In Server Manager, go to Manage, then Add Roles and Features
<img width="246" height="158" alt="image" src="https://github.com/user-attachments/assets/44303f00-a3fc-4fae-945b-da718fc7cf50" />

* Pick defaults, then assign DHCP server as domain controller (DC1-anthony)
<img width="816" height="573" alt="image" src="https://github.com/user-attachments/assets/725019bf-f4c1-4930-8886-58c231379309" />

* in server roles, click DHCP server, and add all features
<img width="801" height="466" alt="image" src="https://github.com/user-attachments/assets/834ce19a-258a-422e-b3a7-d8b8c87d9f55" />

* skip the features tab, and you will be given a warning about the scope of the DHCP server
    * this will remind you to have at least one static IP on the computer
    * you will also need to plan subnets, scopes and exclusions. they will be declared **here** and in the preliminary info in the next lab.
    * ADD DHCP PLANNING HERE
<img width="825" height="389" alt="image" src="https://github.com/user-attachments/assets/b50b8848-4c99-461a-bf24-b4c51bf0aa81" />

* install and restart the destination server automatically
<img width="842" height="588" alt="image" src="https://github.com/user-attachments/assets/34d3254e-2ee2-4c3a-894f-35e03966aea4" />

### Post-Install Config

* look for the flag, it should have a caution label on it.
<img width="125" height="85" alt="image" src="https://github.com/user-attachments/assets/1adfdd4d-588d-432b-b41f-a74cd1b7ebf8" />

* Click the flag, then click Complete DHCP configuration
<img width="424" height="149" alt="image" src="https://github.com/user-attachments/assets/1560db7e-a9ff-4460-bcfd-27940da84fa3" />

* authorize the DHCP server we will need to do this as we are in an Active Directory
    * make sure the user we use is an **Enterprise Admin**
<img width="801" height="595" alt="image" src="https://github.com/user-attachments/assets/2668cabc-c991-4ad2-8679-1c0a8b775509" />

* close and we are good!

### Configuring DHCP Scope

* In Server manager, click Tools then DHCP
<img width="398" height="262" alt="image" src="https://github.com/user-attachments/assets/8c3d37e3-105a-4156-b0f4-96ba4e97a6f0" />

* In the DHCP window, click the dropdown for your computer, right-click IPv4, then select New Scope
<img width="430" height="466" alt="image" src="https://github.com/user-attachments/assets/356a701d-31d9-43cc-bbb0-df71ad361b5e" />

* give a name and description for the server, then assign IPs (this server will be 101-150, with a /24 subnet)
<img width="523" height="423" alt="image" src="https://github.com/user-attachments/assets/bc0a9a13-ebc0-444a-8972-0c81c6828b3a" />

* If you were to add exclusions, they would be here. In this case, we don't need them.
<img width="531" height="445" alt="image" src="https://github.com/user-attachments/assets/6f04143b-a7c6-49cc-85f0-0ae26e3a0f4c" />

* Assign default amount (8 days) for DHCP lease
<img width="531" height="445" alt="image" src="https://github.com/user-attachments/assets/497d48f1-b424-42b2-b300-6425c2c06345" />

* click yes to configure DHCP options for scope
    * settings: 
    * default gateway: 10.0.17.2
    * parent domain: anthony.local
    * server name:  DC1-Anthony
    * server IP: 10.0.17.4
    * skip WINS servers
    * activate scope now
<img width="503" height="411" alt="image" src="https://github.com/user-attachments/assets/d7e8b79f-8bf7-4dbf-8a87-b8501dbae379" />

## Create new VM for templating

* Create a VM for templating
    * same business as before.

### Create the VM we’ll be using to make into a template in your vCenter (not on the nested ESXi VMs for this, more on those later)
Similar process as before, but all on vCenter Server

* Like earlier, we will have to download the file on mgmt, then upload it to the vcenter server.
<img width="1258" height="418" alt="image" src="https://github.com/user-attachments/assets/4f432943-4899-4e7b-bac3-195345701301" />

* Then, right-click your super (super1.anthony.local in my case) and create a virtual machine
<img width="482" height="302" alt="image" src="https://github.com/user-attachments/assets/e0fa1eac-b992-49ce-be10-448f18de7c70" />

* The process to build is just the same as usual, just a couple of things to clarify during install:
    * VMName: UbuntuTemplateBase
    * Location: Super1.anthony.local
    * stored in datastore2
    * compatible with ESXi 8.0 and later
    * guest OS: ubuntu linux 64 bit
    * hardware: everything as shown (thin provisoned)
<img width="796" height="557" alt="image" src="https://github.com/user-attachments/assets/bcf656cf-36d3-4af1-8f8a-5504db32e530" />

* Attach iso to CD setting before boot, and install ubuntu!
    * defaults all the way through
    * credentials user: **deployer** password: <!-- password-->
        * give admin perms to deployer
    * hostname template-anthony
<img width="1137" height="759" alt="image" src="https://github.com/user-attachments/assets/6716e429-c06e-40b6-9daf-caba23c76a00" />
<img width="765" height="609" alt="image" src="https://github.com/user-attachments/assets/d7d98dbe-185d-47ab-a22a-7374fd3c90c3" />

## Creation of VM to template

* VM gets DHCP IP
<img width="729" height="333" alt="image" src="https://github.com/user-attachments/assets/96cacfa4-38a9-44e6-919f-4f2ab0aa449e" />

* did sudo apt update, also sudo apt upgrade
* installed vmware tools
    * did **sudo apt install open-vm-tools**

* Left machine powered down, and set CD to host device
<img width="795" height="696" alt="image" src="https://github.com/user-attachments/assets/dbf44bed-1b0d-4ae1-882b-f2feae2f5fc5" />

*Took a snapshot called base!

## Conversion of VM to template

* in vCenter Server, go into the VMs and Templates view
<img width="808" height="414" alt="image" src="https://github.com/user-attachments/assets/7cad1c1d-3424-40d2-8b46-ff1841a2621f" />

* Right-click the VM and select Template > convert to Template
<img width="683" height="137" alt="image" src="https://github.com/user-attachments/assets/f57e2717-0632-405e-985b-e02f5e96dd34" />

* now that the VM has a new logo, we have a template we can use!
<img width="259" height="238" alt="image" src="https://github.com/user-attachments/assets/4fbf85ef-349d-4bc9-8b43-554db473b05c" />

* Go into shortcuts and find VM Customizations Specifications, then create a new spec called ubuntu Specification
    * Enter Computer name in Clone/Deploy Wizard, domain -> anthony.local
    * US area, Eastern location, clock set to UTC
    * no customization script
    * custom network config, prompt user
    * DNS IP is 10.0.17.4, DNS Search path is anthony.local
<img width="776" height="283" alt="image" src="https://github.com/user-attachments/assets/1a0fbb2b-b54e-4274-90e3-87a3b5bc8daa" />
<img width="1160" height="505" alt="image" src="https://github.com/user-attachments/assets/21e4c52c-064e-4abe-b360-6dd1b09fe85f" />
<img width="1121" height="596" alt="image" src="https://github.com/user-attachments/assets/22950a2f-aece-4f2f-b670-53a2a5b304e1" />
<img width="1119" height="585" alt="image" src="https://github.com/user-attachments/assets/d5202399-6f83-427e-923f-c6c7e5c3b8fe" />
<img width="1072" height="424" alt="image" src="https://github.com/user-attachments/assets/88597050-559e-4b63-8aaf-a5cee9be682f" />
<img width="1110" height="566" alt="image" src="https://github.com/user-attachments/assets/6d8cb10d-e975-4448-add3-fee5619dfd98" />

* complete!
<img width="603" height="480" alt="image" src="https://github.com/user-attachments/assets/26e21e2f-66be-4fa9-9cf5-3dd77b5ad97c" />

## Create New VM from Template

* Right click the template and select New VM from this template
<img width="525" height="324" alt="image" src="https://github.com/user-attachments/assets/9114be48-64e3-4630-8233-ca0384432fa1" />

* assign a name and where it goes
<img width="1123" height="256" alt="image" src="https://github.com/user-attachments/assets/3810b497-3b0c-4093-98a0-8e5377b8d32e" />

* assign to super.1
<img width="1116" height="471" alt="image" src="https://github.com/user-attachments/assets/ea11565a-124d-485e-bd1a-1f8cec909f4e" />

* assign to datastore 2
<img width="1102" height="445" alt="image" src="https://github.com/user-attachments/assets/a207dc2d-d370-48cb-9b31-a7faafd1e185" />

* select customize OS and power on VM after creation
<img width="705" height="392" alt="image" src="https://github.com/user-attachments/assets/28a5ab57-f329-4f7a-880c-f8263d7948d2" />

* select specification
<img width="1109" height="382" alt="image" src="https://github.com/user-attachments/assets/5205b489-e260-4550-9191-be71dc11c66a" />

* Setup a name and networking info
<img width="1108" height="559" alt="image" src="https://github.com/user-attachments/assets/30e05c8e-23ca-4c4f-bb6a-5b910ccff0b4" />

* complete!
<img width="836" height="490" alt="image" src="https://github.com/user-attachments/assets/a0bfb76e-24e6-4f62-8de7-0696799e37fc" />

Deliverable 3.  Find the Cloning Task in the vCenter Task Console and provide a screenshot of the successful deployment similar to the one below.
<img width="725" height="480" alt="image" src="https://github.com/user-attachments/assets/e95d4d02-81e0-4554-b442-4bfc941ee54c" />


## Create 2nd New VM -> Template -> Cloned VM

* Create a rocky VM
    * same business, install iso on mgmt, install in vcenter server
    * thinly provisoned!!
    * user: deployer password: <!-- password -->
         * must be admin
    * install vm-tools and perl
    * at the very end power down, create base snapshot, prepare for conversion
<img width="654" height="557" alt="image" src="https://github.com/user-attachments/assets/1afec845-e783-49d7-95b1-a76c82293d1b" />

* Conversion
    * create kali specficiation
    * same business as other one
<img width="941" height="625" alt="image" src="https://github.com/user-attachments/assets/58e4a67b-46c7-4c91-bf21-bc13bd3921e6" />

Deliverable 4.  Create another VM and Custom specification for Rocky 8.  
Deploy the template with a custom IP address.  Provide a screenshot of both the cloning task as seen in Deliverable 3.  As well as a screenshot of the VMs powered on IP address that should match the one entered during New VM Creation.


***

## Reflections
This lab was hard. I was in the dark on pratically everything and google gemini (from Furkan's advice) was a great addition to my troubleshooting! Definitely a long lab to deal with.
## Misc
* forgot to run as administrator using powershell, caused this issue
<img width="1033" height="313" alt="image" src="https://github.com/user-attachments/assets/f5cfb078-9ffc-474b-868b-e6ff3387c2b6" />

* had to do a separate setup for DHCP and added rules in pfSense just to make the correct adjustments
    * installed remote services on Windows Server
    * created firewall rules to allow DHCP relay on
    * created two scopes for dhcp, one for internal (17.101-17.150) and mgmt (19.10-19.50)

* messed up kali linux i think during the install i deleted something very important, had to reinstall VM
    * next time dont choose installer in boot just choose live 
