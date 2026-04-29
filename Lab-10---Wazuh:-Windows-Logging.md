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

<img width="916" height="654" alt="image" src="https://github.com/user-attachments/assets/30cbcf27-0f7a-4b96-9a14-b3244b3bb906" />


once that is done, type in 

```
Install-WindowsFeature AD-Domain-Services -IncludemanagementTools
Install-ADDSForest -DomainName anthony.local
```

safemodeadmin password: <!-- mang0BreaksRecords. -->

<img width="844" height="417" alt="image" src="https://github.com/user-attachments/assets/959f04c8-0303-438a-b531-95050d24de18" />


dont forget to create a domain named user and admin user

<img width="835" height="329" alt="image" src="https://github.com/user-attachments/assets/042bfed2-70d5-4dfe-8a1a-e2e3bd5b0640" />


## Firewall Configuration (in fw-mgmt)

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

_Deliverable 1.  Install Active Directory Domain Services on mgmt02. Join wks1 to your new domain. Provide a screenshot showing a whoami and an ipconfig /all on wsk1 that indicates you are logged in as a domain user-adm account._

<img width="693" height="433" alt="image" src="https://github.com/user-attachments/assets/2daed69a-a365-4b59-a7c3-577d84a5d12f" />


## Installing Wazuh Agents
Create windows wazuh group
<img width="1079" height="401" alt="image" src="https://github.com/user-attachments/assets/49e2dbb9-27ec-4e5a-90d1-21812aa91282" />


add wks01 and mgmt02 to wazuh via agents
<img width="1047" height="367" alt="image" src="https://github.com/user-attachments/assets/77d21435-cd5f-4d88-9b3e-f9997467edaa" />

```Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'```


_Deliverable 2.  Figure out how to install Wazuh agents on wks1 and mgmt02, remembering MGMT does not enjoy the same internet connectivity as LAN.  Provide a screenshot similar to the one below that shows these agents are registered with Wazuh.  Make sure to create a new Agent. _
<img width="1351" height="910" alt="image" src="https://github.com/user-attachments/assets/05599e16-c7c2-4ff6-a1f4-41f654bd501b" />


## Wazuh Tests

## Reflection