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


## RIP on FW1 and FW-MGMT

## Configure server Wazuh

## Update client logging configurations