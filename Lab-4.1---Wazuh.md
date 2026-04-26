# Lab 4.1 (and 4.2) - Wazuh

### Goal: Install, Configure and prepare Wazuh
***

# Prerequisites

* Complete Lab 3
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->
   

## Installation
install wazuh using this command:
```curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i```

record the password for further use

<img width="423" height="72" alt="image" src="https://github.com/user-attachments/assets/39d05f9b-6b08-469f-890e-699f33aa3522" />

updated password for personal use -> <!-- mang0BreaksRecords. -->

<img width="936" height="189" alt="image" src="https://github.com/user-attachments/assets/61bc11a8-ee96-4af7-b0a8-f0629ad0d7d5" />


_Deliverable 1. A screenshot that clearly shows your wazuh server as accessed via mgmt01 similar to the one below_

<img width="1277" height="386" alt="image" src="https://github.com/user-attachments/assets/f05dcdad-3bb7-4e6e-ad72-bd43540628da" />




## Wazuh/OSSEC Agent on web01

Go to groups, then create a new group called Linux

<img width="770" height="382" alt="image" src="https://github.com/user-attachments/assets/a3001e91-8393-4874-a246-84a2c24ce426" />
<img width="1276" height="388" alt="image" src="https://github.com/user-attachments/assets/79b6baba-3baa-44bd-9b38-924fcf84570f" />

Find the agents screen in Wazuh, Deploy a new agent with the following configuration.
* Redhat/CentoS
* CentOS 6 or higher (Note, it will work on Rocky)
* x86_64
* 172.16.200.10
* Linux
* This will give you syntax for a command that you can run on Web01 to install the agent, but first … 
* Install chkconfig on web01
    * ```sudo apt install initscripts```
* Then run the wazuh provided commands on web01 
* Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

run commands on web01
<img width="1304" height="144" alt="image" src="https://github.com/user-attachments/assets/32e07635-c7a1-40e4-9201-3daa5e80f822" />

<img width="594" height="99" alt="image" src="https://github.com/user-attachments/assets/7b2597c0-f9fe-4fe6-a50e-cd485df1250d" />

reload systemctl and enable wazuh agent

<img width="817" height="259" alt="image" src="https://github.com/user-attachments/assets/840a7042-dd49-42b0-a396-8bd064b9838f" />

_Deliverable 2.  Provide a wazuh screenshot that shows the registered agent on web01_

<img width="1305" height="883" alt="image" src="https://github.com/user-attachments/assets/964f15f4-5289-47e4-b812-0fd1266db42a" />


_Deliverable 3.  Attempt an ssh login using an invalid user on web01 similar to the screenshot below.  Search web01's wazuh security events until you find the associated event._
 * no associated event
 * ssh failed

<img width="541" height="65" alt="image" src="https://github.com/user-attachments/assets/fd7ebd4e-a253-4999-a48a-63a52c65ccc8" />



## Firewall Commands (This is Lab 4.2)

### Fw01

Create firewall zone interfaces

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
```

Set WAN and DMZ firewalls

Deny traffic that doesn't match regulated rules
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
```

log violations of firewall rules

```
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log
```

assign firewall to the respective direction of zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
```
_Deliverable 1:  Provide a screenshot showing a [WAN-TO-DMZ-default-D]  log entry similar to the one above._
* nothing with default-d
* failed ping, logs look wierd
<img width="785" height="233" alt="image" src="https://github.com/user-attachments/assets/ea10949c-5c0d-4a79-b760-2fd214660ad8" />


Allowing HTTP Inbound traffic from WAN to DMZ

```
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to web01"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
```

Allowing connections back from DMZ to WAN
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow packets back from DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
```

_Deliverable 2:  Take a screenshot similar to the one below that shows a failed wget or curl (1) followed by a successful connection to your web server.  Make sure you've deleted the default welcome.conf file, you've restarted httpd and have added a simple index.html banner as shown in (2). 
creating firewalls for DMZ and LAN_
<img width="1047" height="593" alt="image" src="https://github.com/user-attachments/assets/0e2e51b9-04e9-49ab-8ea5-de81cc902f17" />

```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name LAN-to-DMZ default-log
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ

```
Wazuh Agent Rules and Traffic
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent communications"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow packets back from LAN to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
```

_Deliverable 3:  Provide a screenshot similar to the one above of /var/log/messages on fw01 that shows a drop message like the one below, make sure you select the message that indicated PROTO=TCP and DPT=1514 or 1515_
* misses the DPT-1514, DPT=1515
<img width="720" height="109" alt="image" src="https://github.com/user-attachments/assets/de9d8556-392a-40dc-b997-b5f8872a3c4a" />

LAN-WAN and WAN-LAN Rules
```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN to WAN all connections"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow packets back from WAN to LAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 state established

```

_Deliverable 4.  Provide a screenshot of your new LAN-to-DMZ rule 1 that allows established connections back through the LAN-to-DMZ firewall._
 * got a screenshot of the rule, no log of the rule in action
<img width="707" height="197" alt="image" src="https://github.com/user-attachments/assets/6f442d63-738d-48cc-bb9e-3f8d302e5e7c" />


_Deliverable 5:  Submit a screenshot showing a LAN-TO-WAN browsing session between wks01 and champlain.edu_
<img width="630" height="422" alt="image" src="https://github.com/user-attachments/assets/92bfbf9e-723a-45a2-a542-9bd8227dd118" />

_Deliverable 6:  Screenshot showing web session between wks01 and web01._
<img width="583" height="382" alt="image" src="https://github.com/user-attachments/assets/c2c0a7f6-6770-4f08-b65d-d61b3fef835a" />


LAN-DMZ and DMZ-LAN Rules
```
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow 80/tcp from LAN to web01"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 21 description "Allow 22/tcp from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow packets back from DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established

```


### FW-MGMT

Configuration Before this Lab
```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
```

**tcp time!**
1514-1515 from LAN to Wazuh
```
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow 1514,1515/tcp from LAN to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-WAN rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-WAN rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-WAN rule 10 protocol tcp
```
443 from mgmt01 from LAN to Wazuh
```
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```
22 from mgmt01 on LAN to Wazuh
```
set firewall ipv4 name LAN-to-MGMT rule 21 description "Allow 22/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 21 action accept
set firewall ipv4 name LAN-to-MGMT rule 21 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 21 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 21 protocol tcp
```
Allow traffic back into the LAN-to-MGMT firewall
```
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow packets back from LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```
MGMT to LAN, to DMZ, and allow traffic back
```
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'
```
```
set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ all connections"
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'
```
```
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow packets back from MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```

Deliverable 9.  Provide the output of:
show zone on fw-mgmt
<img width="778" height="142" alt="image" src="https://github.com/user-attachments/assets/c3eec94b-f6ac-42ce-acb1-dd8d5bf91d6a" />

Deliverable 10.  Provide the output of: 
show firewall name LAN-TO-MGMT
<img width="664" height="493" alt="image" src="https://github.com/user-attachments/assets/4a87d5db-7010-4096-9720-93354963d1f8" />

Deliverable 11.  Provide the output of:
show firewall name MGMT-TO-LAN
<img width="763" height="506" alt="image" src="https://github.com/user-attachments/assets/d7c496ef-bc03-4c59-bbd5-6c3fa5909915" />



