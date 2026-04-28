# Lab 10 - Wazuh: Windows Logging

### Goal: Install wazuh agents on LAN and MGMT based windows systems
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

## ADDS Installation and Configuration
On Server Manager on mgmt02, navigate to Manage > Add Roles and Features > AD DS:


once that is done, type in 

```
Install-WindowsFeature AD-Domain-Services -IncludemanagementTools
Install-ADDSForest -DomainName anthony.local
```
safemodeadmin password: <!-- mang0BreaksRecords. -->



dont forget to create a domain named user and admin user

## Firewall Configuration

recommended tcp ports to open
```
set firewall group port-group adTCP description "TCP ports for AD join MGMT -> LAN"
set firewall group port-group adTCP port 88
set firewall group port-group adTCP port 135
set firewall group port-group adTCP port 139
set firewall group port-group adTCP port 389
set firewall group port-group adTCP port 445
set firewall group port-group adTCP port 49152-65535
set firewall group port-group adTCP port 53
set firewall group port-group adTCP port 464
set firewall group port-group adTCP port 636
set firewall group port-group adTCP port 3268
```

recommended udp ports to open
```
set firewall group port-group adUDP description "UDP ports for AD join MGMT -> LAN"
set firewall group port-group adUDP port 53
set firewall group port-group adUDP port 389
set firewall group port-group adUDP port 123
set firewall group port-group adUDP port 137
set firewall group port-group adUDP port 138
set firewall group port-group adUDP port 636
```

port groups
```
set firewall ipv4 name LAN-to-MGMT rule 40 description "Allow TCP port-group for AD join"
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 40 destination group port-group adTCP
```
```
set firewall ipv4 name LAN-to-MGMT rule 41 description "Allow UDP port-group for AD join"
set firewall ipv4 name LAN-to-MGMT rule 41 action accept
set firewall ipv4 name LAN-to-MGMT rule 41 protocol udp
set firewall ipv4 name LAN-to-MGMT rule 41 destination group port-group adUDP
```
```
set firewall ipv4 name MGMT-to-LAN rule 40 description "Allow TCP port-group for AD join"
set firewall ipv4 name MGMT-to-LAN rule 40 action accept
set firewall ipv4 name MGMT-to-LAN rule 40 protocol tcp
set firewall ipv4 name MGMT-to-LAN rule 40 destination group port-group adTCP
```
```
set firewall ipv4 name MGMT-to-LAN rule 41 description "Allow UDP port-group for AD join"
set firewall ipv4 name MGMT-to-LAN rule 41 action accept
set firewall ipv4 name MGMT-to-LAN rule 41 protocol udp
set firewall ipv4 name MGMT-to-LAN rule 41 destination group port-group adUDP
```
## Domain Joining
change wks01's DNS to mgmt02

then navigate to ```Control Panel > System and Security > System > Change Computer name, domain, and workgroup settings:```

## Installing Wazuh Agents
Create windows wazuh group

add wks01 and mgmt02 to wazuh via agents

## Wazuh Tests