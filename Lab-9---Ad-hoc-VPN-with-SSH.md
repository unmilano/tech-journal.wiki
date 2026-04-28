# Lab 9 - Ad hoc VPN with SSH

### Goal: RDP from traveler to jump via mgmt02
***

# Prerequisites

* Complete the Assessment
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->

## Enable RDP on mgmt02
in mgmt02, go to server manager -> local server, and click Disabled next to Remote Desktop
<img width="454" height="493" alt="image" src="https://github.com/user-attachments/assets/22277472-dc5f-4b6f-80b3-d5e53c92b5e8" />

## Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02

### WAN-to-DMZ: ssh to jump
```
set firewall ipv4 name DMZ-to-WAN rule 30 description 'SSH to jump'
set firewall ipv4 name DMZ-to-WAN rule 30 action accept
set firewall ipv4 name DMZ-to-WAN rule 30 destination address 172.16.50.4
set firewall ipv4 name DMZ-to-WAN rule 30 destination port 22
set firewall ipv4 name DMZ-to-WAN rule 30 protocol tcp
```

### Allow RDP DMZ-to-LAN
```
set firewall ipv4 name DMZ-to-LAN rule 20 description 'RDP -> MGMT02'
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.200.11
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 3389
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp
```

### Allow RDP LAN-to-MGMT (on fw-mgmt)
```
set firewall ipv4 name LAN-to-MGMT rule 30 description "RDP -> MGMT"
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 3389
set firewall ipv4 name LAN-to-MGMT rule 30 protocol 'tcp'
```

## Research how to invoke an SSH connection from Traveler to Jump, such that RDP connections in that tunnel are redirected to mgmt02.

* could never figure out how to do the command right. This is what i always got (I think the issue is installing sshd on one of the windows boxes, and it just doesnt install for some reason.

<img width="710" height="110" alt="image" src="https://github.com/user-attachments/assets/4b22a9b2-0cac-4ffb-b245-0d0031237fc6" />


## network diagram

<img width="745" height="441" alt="image" src="https://github.com/user-attachments/assets/f0085d0a-1cf0-45b2-8383-d5b78aec5aca" />
