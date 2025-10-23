# Milestone 2: AD, vCenter, and SSO

### Goal: Introduce more functionality to our environment.

"In this module we are going to augment our environment with vCenter.  VMWare's vCenter is used to manage multiple virtualization hosts like your superX.  Even though we only have 1 super server, the management interface provided by vCenter is worth the time needed to install and update it. It will provide us with certain features within the GUI that aren't possible within ESXI alone."

***

# Prerequisites

* Complete Lab 1.
* Create Snapshots of all VMs for a safety net for this milestone (we do not want to do milestone 1 again)
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **root** password: <!-- 1.Cyber.Local!! -->
    * MGMT user: **champuser** password: <!-- password -->
    * Domain Admin user: **admin** password: <!-- mang0BreaksRecords. -->
         * Domain User: **deployer** password: <!-- 1.Cyber.Local!! -->


let's begin!

## Configure DC1-350

### Add Server 19 and VCSA ISOs to DataStore 2

* Go into the datastore browser, then click on the ISOs folder.
* Select upload, then navigate to X:\ISOs\F25\SYS350
* Select and Upload WinServer 2019 (server eval and VCSA ISOs.)
<img width="387" height="514" alt="image" src="https://github.com/user-attachments/assets/d7f7270d-e6ed-49aa-a6e7-63e8807d86d7" />
<img width="608" height="546" alt="image" src="https://github.com/user-attachments/assets/d28daf4f-0fa7-4362-b835-709eefd915ab" />

* Make sure to wait before uploading each iso!
<img width="214" height="90" alt="image" src="https://github.com/user-attachments/assets/90fb4ff5-baf3-4eb4-a361-e5c59e03086d" />


### General Installation
* Like in Milestone 1, we create a new vm, and add the proper amount of hardware and configurations (Set in datastore 2, 2 CPUs, 8 GB RAM,  80GB drive thin provisioned, add to vCDROM)
* add hostname as well (mine is dc1-Anthony)
<img width="985" height="635" alt="image" src="https://github.com/user-attachments/assets/8c045586-260f-4f43-8454-949a07d632ee" />
<img width="485" height="327" alt="image" src="https://github.com/user-attachments/assets/e21783b6-7ec4-4545-9d91-c31ea350913c" />

* When you open the VM for the first time, make sure to mash the keys until the "press keys to load CD" screen is gone.
    * if you don't see the Windows logo and a loading circle (known as a [throbber](https://en.wikipedia.org/wiki/Throbber)), set the cd to host device and then set it back to the cdrom of Windows server. This will basically unplug and replug the cd into the vm.
* Open the machine and config
<img width="628" height="467" alt="image" src="https://github.com/user-attachments/assets/f8ea756e-6f50-4b7b-91cf-4bb8d0fc106f" />
<img width="1014" height="795" alt="image" src="https://github.com/user-attachments/assets/29523fe0-d778-4cdf-9c17-b71ba30c4a4b" />

* Make sure to click Windows Server **standard evaluation**
    * **Never datacenter.**
<img width="752" height="547" alt="image" src="https://github.com/user-attachments/assets/5b5b8999-2925-47c6-b41e-344e55fcd3ff" />

* Keep on clicking through defaults
* Install the "install" installation of windows (only installs windows)
<img width="659" height="498" alt="image" src="https://github.com/user-attachments/assets/b0169f26-9c3f-4f06-b2de-3914fe4a0a20" />

* wait to install, then config as usual (should get a DHCP IP from freeman as default)
<img width="981" height="723" alt="image" src="https://github.com/user-attachments/assets/bce75450-a554-4cb2-9893-eaa817dd04e0" />

* Do control+shift+F3 at the admin password screen (Use onscreen keyboard, click shift, control, then fn, then finally F3)
* The reason we are doing ctrl+shift+F3 is to bypass setting the admin password so we can create a clean Base snapshot without an admin password set, but still be able to configure some settings and sysprep our system. When you restart during the sconfig procedures, you won’t need to be brought back into the admin password set screen, you will just be logged back into the sysprep environment. Ignore the OOBEsysprep pop-up until you’re ready.
<img width="956" height="675" alt="image" src="https://github.com/user-attachments/assets/04d14ffc-58eb-4ff8-a2a3-4340d8cf4eb5" />

* Shut down and power on again.
* go into powershell, then enter sconfig
<img width="585" height="146" alt="image" src="https://github.com/user-attachments/assets/567bee9f-72b2-4314-bea3-ac7ca9059759" />

* On this screen, you will need to download and install all updates **until there are no more recommended updates available**.
    * This will be one of many loading screens. Get popcorn.
* You will also need to set updates to manual, and the time to Eastern Standard Time.
<img width="682" height="426" alt="image" src="https://github.com/user-attachments/assets/627083aa-81be-4b72-8e93-88c6a896be4a" />
<img width="948" height="480" alt="image" src="https://github.com/user-attachments/assets/337f718d-90ee-45d7-84f6-f3c7bab76500" />
<img width="989" height="356" alt="image" src="https://github.com/user-attachments/assets/78f85d53-3de7-4cbd-b761-a665365bfa4f" />

* Quick detour back to vcenter, we will need to install vmware tools before we completely sysprep the system.
* First, open the VM.
* Then, select VM settings then go to guest OS, then click install VMware tools
<img width="559" height="364" alt="image" src="https://github.com/user-attachments/assets/32e4c797-6094-4d74-ac3f-bd1c3386d09f" />

* Then go through the wizard. Choose default options.
<img width="562" height="486" alt="image" src="https://github.com/user-attachments/assets/0651d3aa-c369-430e-bf5b-1e9779bf6ec0" />
<img width="527" height="420" alt="image" src="https://github.com/user-attachments/assets/aac1d29d-aaa8-4113-88f5-f808f341d83a" />
<img width="558" height="448" alt="image" src="https://github.com/user-attachments/assets/2217892c-9c6d-4870-8f69-67cd98335075" />

* **Don't forget to restart!**

* Install SSH and Sysprep the system: [This will be a good script to go off from.](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1)
    * If you can, try to do these commands one by one. It helps recognize if you made a mistake during each step of the sysprep.
    * note: after setting $pw, value for $pw is <!-- 1.Cyber.Local!! -->
    * There is a user called deployer and the password is $pw (located above)
    * If the sysprep command doesnt work (has /oobe /generalize), go and install more updates in sconfig, and try the line again.
    * When the sysprep command finally resolves, the computer will restart. This marks the end of our sysprep!

* Before we start configuring networking info, we need to take a snapshot.
* We will need to change the device's network to 350-internal, and the cdrom to host device.
<img width="921" height="785" alt="image" src="https://github.com/user-attachments/assets/a9b58045-a559-4752-9344-7ca4e1b2198f" />

* Take a snapshot, call it something along the lines of base (Mine is Milestone 2 - Base)
<img width="502" height="385" alt="image" src="https://github.com/user-attachments/assets/2d735108-bc00-479e-873e-2e191f7e86e4" />

* Now that everything is out of the way, we need to do the following:
* Set our administrator password:
    * (when running command prompt as administrator) type in net user Administrator *
    * then type in the password of choice <!-- mang0BreaksRecords. -->
* Change the following IPv4 settings
    * IP: 10.0.17.4/24
    * GW: 10.0.17.2
    * initial DNS: 10.0.17.2
    * Hostname: DC1-Anthony
    * Domain Name: Anthony.Local
* Add ADDS/DNS with Management Tools
<img width="809" height="594" alt="image" src="https://github.com/user-attachments/assets/f16c4615-9b34-4ce8-afaa-01465d0cbbca" />

* Create Forest and promote to Domain Controller
<img width="759" height="599" alt="image" src="https://github.com/user-attachments/assets/e155a0b3-40fe-48e5-817e-b8064900cbd9" />

    * Directory Services Restore Mode password: <!-- mang0BreaksRecords. -->
<img width="778" height="558" alt="image" src="https://github.com/user-attachments/assets/1aadbc1f-5e43-46ab-a497-d0ae79bfdc08" />

    * set netbios name: ANTHONY
<img width="773" height="577" alt="image" src="https://github.com/user-attachments/assets/b75cfb05-b5b0-4b02-92f9-cf20e341a6bb" />
    * Rest are defaults! Don't forget to restart once configuration is complete!
<img width="764" height="559" alt="image" src="https://github.com/user-attachments/assets/75c22276-ef57-4786-b654-aa1db387e43e" />


* Add a domain admin as a member of Domain Admins **and** Enterprise Admins Group
    * user's name is anthony-adm, password is <!-- mang0BreaksRecords. -->
<img width="776" height="551" alt="image" src="https://github.com/user-attachments/assets/445f8dab-b639-4865-87cc-010438c6a63d" />
<img width="543" height="436" alt="image" src="https://github.com/user-attachments/assets/9a1fa0a9-4bf2-46ce-8af1-d7c38c32e968" />
<img width="425" height="556" alt="image" src="https://github.com/user-attachments/assets/c9acde6f-8b2d-42f4-97f6-a4b67ce36e00" />

* Create a zone for 

* Add A and PTR Records for:
    * fw-01 - 10.0.17.2
    * mgmt-01 10.0.17.100
    * dc-01 10.0.17.4
    * superX 192.168.3.201
    * vcenter 10.0.17.3

* First, create a zone for the reverse lookup zones. this will give us a way to tell the server where to look regarding DNS
    * Primary Zone, to all dns servers running on controllers in domain, IPV4 reverse lookup zone, type 10.0.17 for reverse lookup zone, allow secure dynamic updates, 

<img width="633" height="461" alt="image" src="https://github.com/user-attachments/assets/101a6149-c9e2-4221-b257-696337688bb2" />
<img width="609" height="473" alt="image" src="https://github.com/user-attachments/assets/86c3f5dd-f59b-4ff0-a92c-656b55c60a29" />
<img width="507" height="395" alt="image" src="https://github.com/user-attachments/assets/dc953835-0942-4581-af0f-8bf8120a01c8" />
<img width="579" height="458" alt="image" src="https://github.com/user-attachments/assets/cfd21cab-5d46-403f-8518-12b5398ce818" />
<img width="549" height="418" alt="image" src="https://github.com/user-attachments/assets/f3703e40-0738-4b43-ba68-ac0eff08f74a" />

* When inputting the reverse lookup zones (PTR), you will need to do the following:
    * Add a new PTR
    * Input the Host IP address
    * then type in the hostname of the device
    * Click Allow any authenticated user, then click ok!

* It's a similar process for the lookup zones (A)!

* If inputting an IP out of subnet, create a lookup zone for that subnet! (This includes our superX ip [192.168.3.201])


Get to that first deliverable!
_Deliverable 1.  SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With your session show the logged in user, their primary ad groups, and the A records for your primary zone similar to the screenshot below_

<img width="806" height="457" alt="image" src="https://github.com/user-attachments/assets/93b34b50-77ae-4338-993d-2553b8a784ed" />


## vCenter Installation

### Installing vCenter

* Before installing, make sure to do the following:
    * mgmt01 should use the domain controller as a DNS server with anthony.local as the search domain
<img width="655" height="545" alt="image" src="https://github.com/user-attachments/assets/f81a34ca-9e04-491d-87d5-568b9109f972" />

    * nslookup should resolve the vcenter hostname, which we can do by adding an entry in /etc/hosts (this screenshot is pre-install)
<img width="681" height="477" alt="image" src="https://github.com/user-attachments/assets/1a796092-4bb2-492b-a799-5fda6c192118" />
<img width="629" height="163" alt="image" src="https://github.com/user-attachments/assets/aee6971c-526f-4d89-bfa0-d5072e6cea87" />

    * We need to create DNS records for vCenter (10.0.7.3), and ESXi (192.168.3.201) (already done)
    * ESXI host should be sync'd to ntp.org
        * Host->manage>time & date> NTP Server: pool.ntp.org
        * Go to services, find NTP service, ensure it is started and set to start/stop with host
<img width="942" height="544" alt="image" src="https://github.com/user-attachments/assets/92d67df6-d6b9-45be-b7c9-b5d86a802ec9" />
<img width="796" height="453" alt="image" src="https://github.com/user-attachments/assets/07962903-12fc-4bc1-a6e7-bf10cc1a5989" />

Begin Installation

* On mgmt01, mount VCSA ISO and connect to VM
<img width="909" height="742" alt="image" src="https://github.com/user-attachments/assets/3dfb30cd-0e87-4b0d-af4c-7e559003ed14" />

* Then, in mgmt01, navigate to /media/[username]/VMWare VCSA/vcsa-ui-installer/lin64, then run ./installer
<img width="701" height="515" alt="image" src="https://github.com/user-attachments/assets/5f008a46-39e5-4fc3-80fd-478c8ec6a7aa" />
<img width="854" height="694" alt="image" src="https://github.com/user-attachments/assets/d0e7c726-1835-4f7f-9186-764c803526f1" />

* Click install
<img width="1072" height="860" alt="image" src="https://github.com/user-attachments/assets/4fd9c96d-93bc-4a11-b44d-e358568ca033" />

* Click next and accept terms
* For deployment target
    * Input the ip for your EXSi host for the deployment target
    * then you input the username and password for that host (root and <!-- 1.Cyber.Local!! -->
    * Accept Certificate and move on
<img width="1033" height="738" alt="image" src="https://github.com/user-attachments/assets/a63dbd2a-07d9-4e80-b233-6ea9f9574b11" />

* Set VM username and password
    * VM Name: vCenter Server
    * Pass: <!-- mang0BreaksRecords. -->
<img width="1005" height="650" alt="image" src="https://github.com/user-attachments/assets/1e37d6b8-7490-4822-b456-a0314d2b2e0d" />

* Set deployment size to **small**, not tiny, and set storage to default
<img width="1000" height="642" alt="image" src="https://github.com/user-attachments/assets/6ff49def-324f-4a3d-8951-5575340afe5c" />

* I selected the datastore that has all the VMs contained in it, and set the disk to **thin disk**.
<img width="1012" height="702" alt="image" src="https://github.com/user-attachments/assets/aad82033-6218-4e57-9565-1dceee8c122e" />

* Set networking information, don't forget to set network to internal, it is our lan manager
<img width="991" height="648" alt="image" src="https://github.com/user-attachments/assets/09327bf4-6537-4af3-8b27-4308b3fffb24" />

* Confirm settings and you should be good! Once the deployment is done move on two stage 2.
<img width="972" height="477" alt="image" src="https://github.com/user-attachments/assets/7cd5e6d3-a045-4485-89ca-641a8abd69ce" />

* In server configuration:
    * synchronize time with ESXi host, and activate SSH access, both will be useful
<img width="1008" height="656" alt="image" src="https://github.com/user-attachments/assets/9750def8-61a8-4b3d-87e0-45127c621b55" />

* **SSO Configuration**
    * **Domain Name: vsphere.local**
    * **user: administrator**
    * **password:** <--! 1.Cyber.Local!! -->
<img width="1007" height="662" alt="image" src="https://github.com/user-attachments/assets/f496493a-f97c-42f6-abdd-e5c0a42262b2" />

* Join CEIP (shouldn't matter) then complete!
<img width="1003" height="645" alt="image" src="https://github.com/user-attachments/assets/d66dbdcd-4c7f-4141-a6e9-c5780d230f24" />
<img width="1005" height="675" alt="image" src="https://github.com/user-attachments/assets/b1520011-7346-40db-8988-abe04940c1a9" />

### Updating vCenter

* Access your vCenter management interface
    * Go into a web browser, and type https://<vCenter_IP_or_Hostname>:5480, where the vCenter IP is your assigned vCenter ip (10.0.17.3)
    * user is **administrator@vsphere.local**
    * pass is <!-- 1.Cyber.Local!! -->
<img width="617" height="541" alt="image" src="https://github.com/user-attachments/assets/ed486189-b6d9-492c-ba39-3d87b13651bd" />

* head to update, stage and update (in my case, I didn't need it[?], when I checked for updates using check cdrom +url it gave a network error so i have no clue)
    * update will take a long time 10~20 min avg
    * After updating, you may see “no healthy upstream” for ~10 minutes when attempting to reconnect to the main vSphere and vCenter clients
<img width="2241" height="391" alt="image" src="https://github.com/user-attachments/assets/babba257-9963-4c40-a325-9e29f07c7902" />

* Create a new datacenter called SYS350 in the vsphere client, This will be in https://10.0.17.3 (no port)
<img width="1122" height="555" alt="image" src="https://github.com/user-attachments/assets/a92118cc-9a93-42a9-955a-6d4eed6ba499" />

* add the superX as the host to the new datacenter
<img width="698" height="399" alt="image" src="https://github.com/user-attachments/assets/03cee404-d5b1-4012-9fd6-bb28129b0623" />

    * login using credentials
<img width="738" height="381" alt="image" src="https://github.com/user-attachments/assets/1bb2a5ea-be41-4966-92d8-4198236241fb" />

    * lockdown mode disabled
<img width="561" height="451" alt="image" src="https://github.com/user-attachments/assets/607777ce-a80c-4356-ba28-084fd2b2005b" />

    * should be good!
<img width="978" height="467" alt="image" src="https://github.com/user-attachments/assets/8960e3b3-dc40-415a-8673-ac0e555be531" />


Now get Deliverable 2!
Deliverable 2.  Provide Screenshots that show:
* Your current vCenter summary including version (your’s should show an 8.X version)

<img width="1070" height="525" alt="image" src="https://github.com/user-attachments/assets/2623f6c6-f5ff-42f8-81b1-3244c3e80a78" />


## SSO Integration

* Join vCenter to the domain
    * In Windows CMD (run as admin), type in **net stop w32time**
    * Then type in **w32tm /config /syncfromflags:manual /manualpeerlist:"0.pool.ntp.org, 1.pool.ntp.org"**
    * Then type in **w32tm /config /reliable:yes** to verify w32tm as a reliable time source
    * Start the service by typing in **net start w32time**
    * type in **w32tm /config /update** to apply the changes

* Add the anthony.local SSO provider as default
<img width="981" height="621" alt="image" src="https://github.com/user-attachments/assets/83e54c4c-4bb5-4977-a825-ce373fe6192a" />

* Reboot the vCenter server for the identity source to be added
    * use the interface to reboot!
<img width="948" height="594" alt="image" src="https://github.com/user-attachments/assets/6c89ca0d-39be-4932-9487-3a1b07cd24bc" />
<img width="973" height="320" alt="image" src="https://github.com/user-attachments/assets/5917a748-7b89-4b84-8366-25cc7dd83166" />


* add anthony.local domain admins to the vCenter Administrators group
    * after adding the domain in SSO, go to the groups tab in users and groups,
<img width="985" height="567" alt="image" src="https://github.com/user-attachments/assets/7fd8a6c7-3871-4839-a5b9-bd1485b05203" />

    * click administrators, then add members
<img width="224" height="233" alt="image" src="https://github.com/user-attachments/assets/a55bcce8-c797-4657-b70b-8f84e1015dbf" />

    * then add named domain user!
<img width="738" height="451" alt="image" src="https://github.com/user-attachments/assets/d41f3614-5ae6-404f-84b3-aeb358ba5e2e" />

Finally, the last deliverable
Deliverable 3.  Provide a screenshot showing your named domain administrator login in the upper right of the vCenter UI.

<img width="1199" height="743" alt="image" src="https://github.com/user-attachments/assets/c1150f27-947a-4c76-b40e-2ae2d572e0b6" />


***

## General Reflection

* accidentally forgot to put thin provision on the dc1 machine, deleted and quickly reconfigured
* forgot to set internet to vmnetwork to download updates, reconfigured
* added copy-paste functionality to the AD machine to make inputting commands more tolerable
    * didn't work, going to input commands the normal way
<img width="714" height="457" alt="image" src="https://github.com/user-attachments/assets/b7aa02e4-f994-45bc-ae3d-ec3b5dcd6668" />

* When setting the password, the minimum requirements for the password is greater than default bad passwords (1234, password, etc)
* forgot to set password for domain, helped resolve not being able to set a domain for another device.

misc note :license for vSphere expires in 11 days, meaning that this all stops working on **Nov 2nd, 2025**
<img width="489" height="148" alt="image" src="https://github.com/user-attachments/assets/80422e6c-de52-474b-82b8-599a1cca3ba3" />
