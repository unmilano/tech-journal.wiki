# Lab 1 - Routing and DMZ

### Goal: Install and set up our lab environment.

Simple and basic exercise. Gets us into the rhythm of things.

***

# Prerequisites

* Begin your tech journal.
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->
    


let's begin!

# Overview and Checklist

### rw01 - A computer that sits outside the organization's network.
* Add sudo user
* Configure important ip information (ip, mask, gateway, etc)
* Configure ip route to direct certain traffic to the organization's DMZ

### fw01 - A **vyos** router/firewall that connects to the WAN (SEC-350; ISP), DMZ, and LAN networks.
* Add and set adapters in proxmox
* Set hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

### web01 - The organization's Rocky web server in the DMZ.
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Configure important ip information (ip, mask, gateway, etc)
* Set firewall rules
* Configure as web server
* Configure as rsyslog client

### log01 - The organization's Rocky log server (in DMZ for now)
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Configure important ip information (ip, mask, gateway, etc)
* Set firewall rules
* Configure as rsyslog server


## Configuring rw01
Begin by logging into prox01.cyber.local from a **champlain networked** computer.

Once logged in, verify that the network that the system is on is the SEC-350-01 WAN.

<img width="962" height="545" alt="1" src="https://github.com/user-attachments/assets/7851e02c-c9ce-4bfa-a2ea-86bfc7cdf653" />

After verification, log into rw01. You will need to do the following:
* Secure your champuser default account by changing the password
* Add a new sudo user called yourname
* Set your hostname
* Make sure you have a static ip that matches the one in the IP assignments spreadsheet.

<img width="683" height="517" alt="1 2" src="https://github.com/user-attachments/assets/364d7f91-9f60-488d-9fb5-c15dcdffd62b" />
<img width="715" height="225" alt="1 3" src="https://github.com/user-attachments/assets/92f6eaf7-4fd7-45f0-85ce-a8c00efb97a7" />

_Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your Proxmox console name and your browser window similar to the screenshot in the lab document._

<img width="1278" height="669" alt="1 4" src="https://github.com/user-attachments/assets/0f726769-2973-4bd2-855e-686ea5d175b2" />


## Configuring basic routing on fw01

For fw01, we need to set the routing information so that it is connected to the WAN (SEC-350-01-WAN), LAN (SEC-350-01-LAN-firstname.lastname), and DMZ (SEC-350-01-DMZ-firstname.lastname) networks.

<img width="774" height="305" alt="image" src="https://github.com/user-attachments/assets/8edc48a6-f7b5-480a-b4a6-a6904cbcd506" />

Before we do any VyOS configuration, we need to set the hostname of the machine. This is done doing the following commands below, after you log into the machine:

```
configure
set system host-name fw01-anthony
commit
save
exit
```

We need to assign the IP addresses, and label the machines. A similar process is done here:

```
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description ANTHONY-DMZ
set interfaces ethernet eth2 description ANTHONY-LAN
set interfaces ethernet eth0 address 10.0.17.110/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit
save
exit
```

Once complete it should look like this:
<img width="1135" height="359" alt="image" src="https://github.com/user-attachments/assets/de06572a-7b7e-4ecb-ab0d-7370744628b2" />

### Gateway and DNS
The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
```

_Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below._

<img width="831" height="192" alt="image" src="https://github.com/user-attachments/assets/9d79c0db-13fe-440f-8366-4973f02ed66c" />


## Configuring web01

Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

<img width="643" height="525" alt="image" src="https://github.com/user-attachments/assets/e9678ba9-6bb7-4d2c-82d4-73987d9467b0" />

Complete the following:
* set the IP to 172.16.50.3/29
* add a sudo user named anthony
* change the hostname to web01-anthony
* set the gateway to
* set the DNS servers
* everything needs to automatically connect



## Configuring fw01 DNS forwarding
```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

<img width="775" height="282" alt="image" src="https://github.com/user-attachments/assets/1f8fb8d9-b782-4029-8b65-581d52a1b954" />

_Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com._
<img width="619" height="189" alt="image" src="https://github.com/user-attachments/assets/a3aa1b19-de5c-4e96-b947-78464783cd92" />

Tell fw01 to forward DNS requests from the DMZ interface.

<img width="717" height="249" alt="image" src="https://github.com/user-attachments/assets/b41ac242-686f-417c-9a5d-fbdc12856bbd" />

_Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well._
<img width="766" height="186" alt="image" src="https://github.com/user-attachments/assets/2c260eb7-5e22-4418-ad4b-8e11a6c8e5a1" />


## Configuring log01

...

## Configuring httpd and firewall on web01

set the networking information, don't forget to also edit the routing information to that any address in the DMZ routes via the firewall's WAN interface.

<img width="518" height="547" alt="image" src="https://github.com/user-attachments/assets/8ab6cb79-9737-49fd-8d9a-f7bb

_Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server._

<img width="550" height="314" alt="image" src="https://github.com/user-attachments/assets/40d4c11c-131b-4679-9d69-2074b7b50f8f" />


## Configuring rsyslog services on log01

..


## Vyos Journal Entry

_Deliverable 9.  VYOS Tech Journal Entry.  Create an entry in your Tech Journal on vyos. Make sure you document the commands used throughout the course of this lab, like setting the hostname, interfaces, gateway, nat and dns forwarding. Provide a link. _

### Setting Interfaces

```
set interfaces ethernet ethX address IPADDRESS/MASK
```

### Setting Gateway and DNS

```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

### Setting NAT and DNS forwarding

```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
```

___

## Current Network Diagram

_Deliverable 11.  Create your own network diagram that encompasses all of the systems and networks you have worked with thus far. This should always be included in your tech journal for each lab, and it will change over time. You can use any tool that you would like to, whether it’s Lucid Chart, Draw.io, or crayon and paper. Your network diagram should include clear representation of:_

<img width="618" height="336" alt="image" src="https://github.com/user-attachments/assets/c7567432-8c83-4174-bc2b-426705257fbf" />
