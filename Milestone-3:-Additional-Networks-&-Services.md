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

* click install ubuntu
<img width="806" height="574" alt="image" src="https://github.com/user-attachments/assets/30f303ab-bd86-4ab2-b78b-fa6b5544853c" />

* then English keyboard (ideally US in our case)
<img width="770" height="551" alt="image" src="https://github.com/user-attachments/assets/982743fb-f0ff-4e1f-a26a-e7c042c26f63" />

* normal installation
<img width="972" height="499" alt="image" src="https://github.com/user-attachments/assets/75ae2d20-73bf-40ed-9dcd-8d714b30a09e" />

* Erase disk!
<img width="675" height="201" alt="image" src="https://github.com/user-attachments/assets/7fd53de8-5a47-4242-b21c-54e37ae78544" />

* New york timezone, hostname and user credentials
    * hostname: web01-anthony
    * user: **anthony** password: <!-- password -->
<img width="645" height="352" alt="image" src="https://github.com/user-attachments/assets/647fe65d-e12e-4eaf-9cd7-c3a05da4897c" />

In **dc1-anthony**

* add reverse and forward lookup zone for the machine
* go to server manager, tools, then DNS
    * primary zone, domain controllers in domain,  IPv4 lookup zone, 10.0.18 network id, allow only secure dynamic updates
* add reverse lookup zones first
<img width="805" height="397" alt="image" src="https://github.com/user-attachments/assets/c887cc79-d0b4-4458-bcce-6592d410df09" />

* then forward lookup zones
<img width="789" height="391" alt="image" src="https://github.com/user-attachments/assets/8a0d7f4d-8181-4ae5-a804-efa8c427f5d6" />


We are now good to install!
<img width="862" height="566" alt="image" src="https://github.com/user-attachments/assets/dbf66116-9993-45c2-8fbf-ddd668a2d757" />

### IP and web page

* Configure Network Settings
    * IP: 10.0.18.1/24
    * GW: 10.0.18.2
    * DNS: 10.0.17.4, 8.8.8.8
    * Domain: anthony.local
<img width="754" height="655" alt="image" src="https://github.com/user-attachments/assets/cd5eda5b-6b1c-4ddd-aa7a-bb2a32ae6641" />

### installing webserver

nginx install   
 * type in sudo apt-get upgrade || sudo apt-get install nginx

turn on nginx and turn it on during startup
 * **sudo systemctl start nginx**
 * **sudo systemctl enable nginx**
    * verify with **sudo systemctl status nginx**

make sure the firewall works with connections relating to nginx
* **sudo ufw allow 'Nginx HTTP'**

Create a place to store the website on the machine, then create html file (populate!)
* **sudo mkdir -p /var/www/mywebsite/html**
* **sudo nano /var/www/mywebsite/html/index.html**
    * what my index.html file looks like:
<img width="367" height="349" alt="image" src="https://github.com/user-attachments/assets/742c3f07-b9eb-4334-9f0d-f923dd45531f" />

**Configuring Nginx to display the website**
create a server block
* **sudo nano /etc/nginx/sites-available/mywebsite**
    * this will be our configuration
<img width="761" height="411" alt="image" src="https://github.com/user-attachments/assets/2915057f-5575-47dc-a303-d021d21607d4" />

enable server block
* **sudo ln -s /etc/nginx/sites-available/mywebsite /etc/nginx/sites-enabled/**

test config
* **sudo nginx -t**
<img width="729" height="87" alt="image" src="https://github.com/user-attachments/assets/818fb5ab-02e8-4cea-9916-6fca061a7be8" />

restart and check on any other interface!
* **sudo systemctl restart nginx**

<img width="1221" height="362" alt="image" src="https://github.com/user-attachments/assets/219d9825-d3f0-4c97-b0a4-67fb32eb0261" />


## Creating Backup01-anthony Server

* define name and OS of VM
<img width="679" height="251" alt="image" src="https://github.com/user-attachments/assets/543ab82f-1db9-4d81-baab-5f9b8ece045f" />


* place in datastore where all vms go (in our case, datastore 2)
<img width="688" height="177" alt="image" src="https://github.com/user-attachments/assets/377c0aac-e105-4679-aa93-4641c58a7352" />


* Set hardware settings to same/similar settings to mgmt01 (THIN PROVISIONED)
<img width="661" height="431" alt="image" src="https://github.com/user-attachments/assets/4fe3a2bc-d403-4ba0-80eb-1088c90109b7" />


### Configuration

* click install ubuntu
<img width="806" height="574" alt="image" src="https://github.com/user-attachments/assets/30f303ab-bd86-4ab2-b78b-fa6b5544853c" />

* then English keyboard (ideally US in our case)
<img width="770" height="551" alt="image" src="https://github.com/user-attachments/assets/982743fb-f0ff-4e1f-a26a-e7c042c26f63" />

* normal installation
<img width="972" height="499" alt="image" src="https://github.com/user-attachments/assets/75ae2d20-73bf-40ed-9dcd-8d714b30a09e" />

* Erase disk!
<img width="675" height="201" alt="image" src="https://github.com/user-attachments/assets/7fd53de8-5a47-4242-b21c-54e37ae78544" />

* New york timezone, hostname and user credentials
    * hostname: backup01-anthony
    * user: **anthony** password: <!-- password -->
<img width="745" height="433" alt="image" src="https://github.com/user-attachments/assets/54fda2ef-f381-4963-bcbe-28730ea5987a" />

* Configure Network Settings
    * IP: 10.0.19.1/24
    * GW: 10.0.19.2
    * DNS: 10.0.17.4, 8.8.8.8
    * Domain: anthony.local
<img width="789" height="678" alt="image" src="https://github.com/user-attachments/assets/d5c32f33-dc2b-4d9b-8b7d-7f15a7b2ac8c" />


In **dc1-anthony**

* add reverse and forward lookup zone for the machine
* go to server manager, tools, then DNS
    * primary zone, domain controllers in domain,  IPv4 lookup zone, 10.0.18 network id, allow only secure dynamic updates
* add reverse lookup zones first
<img width="806" height="381" alt="image" src="https://github.com/user-attachments/assets/2b65d026-4b40-42e3-9120-2feaec3ebb31" />

* then forward lookup zones
<img width="824" height="384" alt="image" src="https://github.com/user-attachments/assets/977c70ca-2629-4e07-829c-a8ee0987b219" />


## Configuring Firewall Settings (UPDATE LATER)

make the settings look like this in pfsense

<img width="908" height="441" alt="image" src="https://github.com/user-attachments/assets/b75f2d48-1ff8-416e-9f07-21a24843d9f5" />

<img width="900" height="266" alt="image" src="https://github.com/user-attachments/assets/2233c743-c0a5-4834-bd7b-1aab3d1f676e" />


Deliverable 1: I. Record a video that shows the following:

### Networks
* Web01 has an IP on DMZ and can ping the Internet (good)
* Backup01 and MGMT01 have IPs on MGMT and can ping the Internet (good)
### Firewall settings
* Use pings to show DMZ can't connect to LAN/MGMT servers (good)
* Use curl or browser to show MGMT can get to web01 webpage

https://github.com/user-attachments/assets/6639d9d7-4c31-40e9-a204-e75dfb040379

## Reflections

Only issues was learning how to configure nginx, and learning how to rules interface works in the pfsense webconfigurator. Very smoove sailing during this lab.

***

## Things I messed up
* When configuring network, accidentally assigned freeman network, and 350-internal to eachother instead of the right spot (resolved, use mac addresses, not vmx# to define the network interface.
<img width="489" height="555" alt="image" src="https://github.com/user-attachments/assets/ce68c33e-a05f-4ba6-a66a-6d4d8d813746" />

* Rule 99 Action Accept All accepts all connections (keep this in mind for the future, to allow a machine to allow all connections during configurations)
