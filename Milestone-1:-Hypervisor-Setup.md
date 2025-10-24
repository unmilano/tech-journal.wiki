# Milestone 1: Hypervisor Setup

### Goal: Install and set up our lab environment.

Simple and basic exercise. Gets us into the rhythm of things.

***

# Prerequisites

* Begin your tech journal.
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **root** password: <!-- 1.Cyber.Local!! -->
    * MGMT user: **champuser** password: <!-- password -->


let's begin!

## ESXi Install
* To install EXSI on our systems, we will need the following:
    * A bootable ESXI usb with RUFUS and ESXI iso
    * A spot in the SuperMicro server rack to install from (declared in email)
* First, plug the USB into the Super
* Access your Super server in your browser using the assigned ip address (**Mine is 192.168.3.151**), this will be important for later)
<img width="491" height="523" alt="image" src="https://github.com/user-attachments/assets/034644ac-97cd-4c97-aad9-4d660d9781ad" />

* Use the iKVM (virtual machine) to boot into your server, and mash F11 to boot into the usb.
    * This next screen should show after a little while, it takes a bit to proccess everything.
<img width="600" height="400" alt="EXSI INSTALL2" src="https://github.com/user-attachments/assets/0ae9d962-a318-4601-a024-51fae8bb8b49" />

* Pick defaults as you go through
* Once you are prompted to choose a disk in EXsi, choose the smaller of the two. **Create a strong root password. This will be important.**
* Unplug the virtual media when complete, then reboot the box.
<img width="600" height="400" alt="EXSI INSTALL8" src="https://github.com/user-attachments/assets/72d01459-0a62-4eb2-9428-8a96c595c85b" />

* Once completed, the box should pick up an ip address attached to machine, in this case, the Freeman room DHCP.
<img width="431" height="288" alt="image" src="https://github.com/user-attachments/assets/ed173775-0ae9-47d7-9d57-399da133dab4" />


## NET Install

* Login using the password you created. The username will be root.
    * When pressing **F2**, use the virtual keyboard. It is so much better than a real keyboard.
<img width="583" height="274" alt="net install 1" src="https://github.com/user-attachments/assets/b96c92d0-892d-4da2-9d0f-1bcd7235cbe6" />

* Using the network and hypervisor assignments spreadsheet, assign the corresponding IPv4, DNS, and hostname information to the system. **Don't forget to save everything once you're done.**
<img width="600" height="400" alt="net install 2" src="https://github.com/user-attachments/assets/d56f5e89-1f2a-4bb1-95e6-b0d0a823f87d" />
<img width="600" height="400" alt="net install 3" src="https://github.com/user-attachments/assets/da6fe6f0-a4ab-4143-99e4-40318ebb9582" />
<img width="600" height="400" alt="net install 4" src="https://github.com/user-attachments/assets/809a3583-f715-4160-9387-cd44467e2ef4" />
<img width="600" height="400" alt="net install 5" src="https://github.com/user-attachments/assets/d2c104d4-3b6e-45fd-90ce-f267baae4e99" />
<img width="600" height="400" alt="net install 6" src="https://github.com/user-attachments/assets/040dab08-0488-40d1-8b3a-0ce51b3cf2c5" />
<img width="600" height="400" alt="net install 8" src="https://github.com/user-attachments/assets/d93d1468-9159-4f7b-a4f8-d21973044fee" />

### We are now complete with our first deliverable!

<img width="1256" height="959" alt="1" src="https://github.com/user-attachments/assets/8187dec4-b5eb-4b75-afde-d5cbff2625c7" />

## Datastores Config

* In order to access the datastores, go to Vsphere, which will be the same IP address we assigned to the ESXi machine. (Should be 192.168.3.201, in this case)
* Log in using the credentials we created in the NET machine, then click storage on the right-hand side, below virtual machines

<img width="538" height="113" alt="datastores 0 5" src="https://github.com/user-attachments/assets/b5afb50d-baa8-4486-ab0d-89af0f1b71c1" />
<img width="238" height="248" alt="datastores 1" src="https://github.com/user-attachments/assets/0a1b1122-0baf-4770-bf3b-53495ac2fe83" />

* Right-click the datastore in question and then rename to **datastore1-super1**, and **datastore2-super2**.
<img width="521" height="378" alt="datastores 2" src="https://github.com/user-attachments/assets/d3ca0b49-31cd-435c-a830-bbbaa624f779" />
<img width="611" height="277" alt="datastores 3" src="https://github.com/user-attachments/assets/fd52c7ce-bc82-41b3-943e-cbdef49ac72f" />

* To add and store the isos we will need to setup the lab , right click the the datastore with the most storage, click create directory, then click upload
<img width="476" height="365" alt="datastores 4" src="https://github.com/user-attachments/assets/8ed188e0-7a50-426a-b968-f94fc7e97d24" />
<img width="1077" height="540" alt="datastores 5" src="https://github.com/user-attachments/assets/091df3a6-7435-4a98-b839-e833ac34edd9" />
<img width="562" height="284" alt="datastores 6" src="https://github.com/user-attachments/assets/21bec4d7-6638-4864-aabe-be40a3c0b03b" />
<img width="1745" height="694" alt="datastores 7" src="https://github.com/user-attachments/assets/20142658-94b9-4d4d-9774-eb468aec6ded" />
<img width="571" height="288" alt="datastores 7 5" src="https://github.com/user-attachments/assets/34501e4b-3ee6-47bd-b471-b07fd9f6e30a" />

* and you're done!

### vSwitch Creation

* While in the vsphere client, click the networking tab on the left hand side. 
<img width="222" height="348" alt="datastores 8" src="https://github.com/user-attachments/assets/49711ca4-b37b-44a3-9b56-b5422def626e" />

* Go to the virtual switch tab, then add standard virtual switch
   * While configuring rename, then click add.
<img width="1028" height="228" alt="datastores 9" src="https://github.com/user-attachments/assets/daa449fa-0610-4ed7-a0d6-e001ef2ffd9a" />
<img width="810" height="359" alt="datastores 10" src="https://github.com/user-attachments/assets/dd64153d-6f5e-46d0-92cf-4cc7afc1b9c2" />

* Go to the port group tab and add a new port group
   * Rename, and also add our newly added virtual switch to the port group
<img width="590" height="224" alt="image" src="https://github.com/user-attachments/assets/aae58140-3d63-428e-9f80-a965bef001b1" />
<img width="1010" height="253" alt="datastores 11" src="https://github.com/user-attachments/assets/cdf7ee38-8033-4bd8-8e97-9fe81087b122" />

* we are done!

## pfSense and MGMT VM Install

### pfSense VM  + Default Config

* To install pfSense VM, go to the virtual machines tab in Vcenter, then click create / register VM
<img width="1134" height="730" alt="pfsense 1" src="https://github.com/user-attachments/assets/1c7c8e9b-a37b-4442-99dd-a74c500a5693" />

* In your configuration, name the VM "PF-X", where X is your assigned "super" number (1), then set the compatibility to ESXi 7.0, the Guest OS Family to Other, then the guest OS version to FreeBSD 11 (64-bit)
<img width="951" height="600" alt="pfsense 2" src="https://github.com/user-attachments/assets/a6b0ecb6-1f38-491d-942c-e4cef72e6f12" />

* Select the datastore with the smaller storage of the two (In my case, it was datastore2)
<img width="981" height="611" alt="pfsense 4" src="https://github.com/user-attachments/assets/b57d12cb-587e-4930-9043-34b0dbe5008a" />

* Set the virtual hardware to 1 CPU, 2 GB of RAM, 8GB of storage, and remember to set the disk provisioning to thin provisioned, 2 network adapters; one to the VM network and one to 350-internal
<img width="945" height="593" alt="pfsense 4a" src="https://github.com/user-attachments/assets/f867f991-d4c5-48e0-bfd5-7150ee9feb6d" />
<img width="973" height="618" alt="pfsense 5" src="https://github.com/user-attachments/assets/407933ad-15a6-46ba-8bfa-63df0fdb988c" />

* Confirm everything and install!

### Pfsense setup / configuration

* to prepare base snapshot, click the vm (pf-1), then click actions
* click edit settings, then set the CD/DVD drive to host device
* click actions (this may take a couple tries, then click snapshots, then take snapshot)
    * (make sure to insert the .iso and connect before booting to install. )
<img width="487" height="622" alt="pfsensea 3" src="https://github.com/user-attachments/assets/609d0ce1-bd34-47ca-be17-9ba47d228520" />
<img width="560" height="416" alt="pfsensea 3a" src="https://github.com/user-attachments/assets/3a98fec9-8fd4-40c5-afde-c171da93411e" />

* installing pfsense
* enter through, all base configurations
<img width="749" height="463" alt="pfsenseb 1" src="https://github.com/user-attachments/assets/28930df7-464d-4780-a2d1-53fe5bce5240" />

* set ips for interfaces
* wan (vmx0): 192.168.3.11; lan (vmx1): 10.0.17.2
<img width="860" height="476" alt="pfsenseb 2" src="https://github.com/user-attachments/assets/219dfc25-e814-42d4-9692-f82bcc91015f" />


### MGMT VM

* very similar process to installing pfSense VM
    * click register vm
    * name mgmt-01; esxi 7 compatibility, guest os other, guest os FreeBSD 12+ 64
    * install on datastore2
    * set to 2 cpu, 5 gb, 30gb
    * set only to vm network for installation

<img width="1070" height="661" alt="mgmt 1" src="https://github.com/user-attachments/assets/5607f568-a267-41f7-a4da-ec5be26178ca" />

## MGMT Installation 

* enter through once vm gets through (enter/space is fine)
    * (make sure to insert the .iso before booting to install)
* press install ubuntu
* click install xubuntu, then English
* minimal installation
* New York time zone (est)
* name: Anthony, hostname:anthony-mgmt-01, set username and password
<img width="1070" height="661" alt="mgmt 1" src="https://github.com/user-attachments/assets/86c648c6-7ff0-4c74-9a2f-0fad1679c403" />
<img width="877" height="672" alt="mgmt 2" src="https://github.com/user-attachments/assets/db96a516-6484-4292-a21c-8c9d7939bc7d" />
<img width="853" height="693" alt="mgmt 3" src="https://github.com/user-attachments/assets/4d84781e-ce1d-4cfe-bc87-2b50daf035ce" />
<img width="764" height="540" alt="mgmt 4" src="https://github.com/user-attachments/assets/b2f0f50a-16c2-4fc1-b326-9c0d17fd338f" />
<img width="836" height="641" alt="mgmt 5" src="https://github.com/user-attachments/assets/ff7ae9e7-9250-44f0-8e18-7cab0c0bc135" />
<img width="675" height="555" alt="mgmt 6" src="https://github.com/user-attachments/assets/ed8798c6-91b4-42fe-a173-da6f1cd4c859" />

## pfSense Webconfig

* default user name and password (admin and pfsense respectively)
* hostname: pf-1, domain: home.arpa, DNS 8.8.8.8; 8.8.4.4
* default time server
* update upstream gateway for wan to be default gateway 10.0.17.2
* Uncheck rfc1918 private networks

<img width="1268" height="884" alt="pfsensec 1" src="https://github.com/user-attachments/assets/032d6a18-034c-40fb-80f5-3f64a18bc7fe" />
<img width="829" height="645" alt="pfsensec 2" src="https://github.com/user-attachments/assets/d86e87da-94d8-4c6a-b42b-7d82af8357eb" />
<img width="1011" height="517" alt="pfsensec 3" src="https://github.com/user-attachments/assets/a693429f-b88d-4a63-bdf1-4eb5848e8660" />

***
# Recreation of network diagram
<img width="768" height="613" alt="image" src="https://github.com/user-attachments/assets/d4ce55cb-c1cf-4141-ac59-aef87b036e5f" />


# General Reflection

As I went through the lab, I had a good time. The instructions made sense, there were plenty of places to screenshot important parts of each deliverable, and small hiccups in the lab were resolved in a couple of minutes. The issues I ran into are documented below.

## Issues I Ran Into

### Once I completed the lab, I was not able to deliverable 4, which is a ping to Google, proving that not only was the firewall(pfSense vm) connected to the DNS, which connects me to the internet, but also that the MGMT box is connected properly to the firewall.

* I tried to go into the pfSense webconfig general setup, and changed **DNS resolution behavior to use remote DNS servers, ignoring Local DNS**
    * I also switched that setting back to local DNS, falling back to remote DNS Servers. **Neither** of these options worked.
* I tried to change the ipv4 gateway to **192.168.3.250** (allowed the firewall to ping google, which is good!)
* I tried to edit the **/etc/resolv.conf** file on the **mgmt machine**, which didn't change anything. (could be good for future issues regarding mgmt network config)
* used **nmcli** (just showed the ports)
* went back into webconfig and turned both dnsforwarder and dns resolver on and off (nothing happened)
* turned on dns resolver, enabled forwarding mode (nothing happened)
* went into the webconfigurator, and was told that the LAN **interface did not need an upstream gateway**, and removed it. (This is because this interface connects machines in the local network together, and only needs to have a gateway to the outside world, in this case, would be our WAN interface **192.168.3.11**)
* also unchecked block bogon networks in the WAN interface in pfSense webconfig, just in case