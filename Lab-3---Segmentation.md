# Lab 3 - Segmentation

### Goal: Segment our network by adding a new firewall and a new network (MGMT)
***

# Prerequisites

* Complete Lab 2
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->
    
## Configure WKS01

New named admin user
new hostname
configured network settings

<img width="427" height="476" alt="image" src="https://github.com/user-attachments/assets/8c768390-28a3-49fb-813f-af84d8cc9ffc" />

<img width="730" height="365" alt="image" src="https://github.com/user-attachments/assets/ad8047b3-a681-45d8-be4e-5c325b290883" />


<img width="716" height="337" alt="image" src="https://github.com/user-attachments/assets/ac139ace-745d-4efb-a422-5a30e47f8f6d" />


## Update fw01 - LAN Configuration

creating nat rule for mgmt to wan

<img width="570" height="365" alt="image" src="https://github.com/user-attachments/assets/f3f49b36-f113-4262-ad1a-00352a39ff8a" />


_Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:_
_show results of the whoami command_
_hostname command_
_ping champlain.edu_


<img width="555" height="290" alt="image" src="https://github.com/user-attachments/assets/bc48e75e-7d3c-4ff3-b718-bcfe6eaaeb30" />

_Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:_

<img width="772" height="509" alt="image" src="https://github.com/user-attachments/assets/80569060-93bf-4b2b-aac6-c0123d08bad8" />

## Configure fw-mgmt
Set the network adapters to LAN and MGMT respectively.

<img width="681" height="125" alt="image" src="https://github.com/user-attachments/assets/18244e14-1b7d-4035-b32f-04791a92a0ff" />


set hostname, create named user with pw

<img width="843" height="339" alt="image" src="https://github.com/user-attachments/assets/58098388-ad27-420d-88da-a6a3b2299a90" />

configure interfaces

<img width="672" height="152" alt="image" src="https://github.com/user-attachments/assets/1c82653c-0e6a-4564-9156-73514cfdf69c" />

<img width="839" height="259" alt="image" src="https://github.com/user-attachments/assets/df7342e0-d153-4f09-ab7c-6929c69d927d" />

set gateway next-hop and name server to the fw01's LAN interface address

```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
```

set up DNS forwarding so requests are allowed from the management subnet and interface

```
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
```

## Configure mgmt02

Place mgmt02 on the mgmt segment

<img width="832" height="57" alt="image" src="https://github.com/user-attachments/assets/61f84b53-c3ea-4f3f-9a4d-b8014e0f5d7e" />

I added a new user to the admin group, changed champuser password, configured the network settings, and changed the hostname

<img width="435" height="486" alt="image" src="https://github.com/user-attachments/assets/156e3709-a15d-442c-916b-16b070ffc202" />
<img width="764" height="377" alt="image" src="https://github.com/user-attachments/assets/3e262924-8870-4491-a880-cc0521607da1" />
<img width="676" height="264" alt="image" src="https://github.com/user-attachments/assets/022dcfce-b1a6-477d-9497-72b28241bc84" />


## RIP on FW1 and FW-MGMT
set RIP on FW01
<img width="537" height="113" alt="image" src="https://github.com/user-attachments/assets/e9de5afc-77d0-4ed3-9f69-3c361949240f" />

Set RIP on fw-mgmt

<img width="459" height="58" alt="image" src="https://github.com/user-attachments/assets/1dab19c2-b06b-446d-8176-b1b3f69c9bce" />

_Deliverable 3.  On mgmt02, provide a screenshot similar to the following one:_

<img width="494" height="288" alt="image" src="https://github.com/user-attachments/assets/99012f1c-2e9e-4713-9228-634c194d6e5e" />


## Configure server Wazuh
configure IP information, hostname, named admin user
- dont forget to do ```sudo netplan apply``` after configuring network settings!

<img width="474" height="504" alt="image" src="https://github.com/user-attachments/assets/20f7b736-9ded-4e8c-ba82-da3ca5cd56ee" />

<img width="534" height="60" alt="image" src="https://github.com/user-attachments/assets/ae3b518d-b5e1-495c-a247-9d44d9a59f69" />


<img width="437" height="323" alt="image" src="https://github.com/user-attachments/assets/6dc52a38-3509-44ea-b034-38774146beb8" />

<img width="633" height="413" alt="image" src="https://github.com/user-attachments/assets/68d34e8e-1dd8-4bc9-8c6c-667d441020ff" />

_Deliverable 4.  On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server._

<img width="859" height="494" alt="image" src="https://github.com/user-attachments/assets/23dfb75c-e202-4f3f-8490-207fe6e0d307" />


## Update client logging configurations

_Deliverable 5.  On mgmt1, provide a screenshot similar to the one below showing:_
_ssh from mgmt1 on LAN to wazuh on MGMT_
_another ping to google_
_traceroute to champlain.edu with 4 hops_
<img width="719" height="464" alt="image" src="https://github.com/user-attachments/assets/d3afad83-9793-4dde-a551-29881abb98d7" />


_Deliverable 6.  A screenshot similar to the one below shows a ping from web01 to wazuh._
<img width="510" height="129" alt="image" src="https://github.com/user-attachments/assets/948b4e1d-e57e-4ff7-8243-1f34d534569a" />

_Deliverable 7.  Export the firewall configurations at the end of Module 03 for fw-mgmt and fw1.  The following command line will provide the most usable format.  Provide screenshots or links to your firewall configurations in github._
<img width="380" height="277" alt="image" src="https://github.com/user-attachments/assets/886d5c3e-eaef-4a91-9f35-e7c45fdbee16" />
<img width="738" height="479" alt="image" src="https://github.com/user-attachments/assets/3bd206ff-ed21-4695-b115-4f8d36a2a47d" />



## Current Network Diagram

<img width="642" height="387" alt="image" src="https://github.com/user-attachments/assets/658d0546-f555-4cd2-87cf-91204383ffc8" />

