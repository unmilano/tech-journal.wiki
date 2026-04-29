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

_Deliverable 3.  Login to a regular domain user account yourname@yourdomain on wks1. This should be a successfully valid connection.  You should be able find the workstation login event within the events for the wks1 agent._

<img width="1274" height="579" alt="image" src="https://github.com/user-attachments/assets/2b1c37f3-515e-42fe-98af-ffeea6e0637b" />
<img width="1348" height="726" alt="image" src="https://github.com/user-attachments/assets/fffbab1a-cd3a-4817-80a1-34ba2ee46e5d" />

_Deliverable 4.  Login to a junk account ‘eviluser@yourdomain’ on wks1.  This should fail. Find the event where data.win.eventdata.targetUserName=eviluser_

<img width="824" height="850" alt="image" src="https://github.com/user-attachments/assets/123632d5-422f-455d-b3fb-31f316f6b3c3" />

_Deliverable 5.  RDP from wks1 to mgmt02 using your valid domain user-adm credentials.  Find the event that shows that connection._

<img width="876" height="685" alt="image" src="https://github.com/user-attachments/assets/d77201af-87e4-4e09-8cf7-72b2b7532d6d" />
<img width="488" height="468" alt="image" src="https://github.com/user-attachments/assets/20aa135a-8c5a-481f-adcc-eacf72aadd0d" />
<img width="1140" height="272" alt="image" src="https://github.com/user-attachments/assets/1c7a2f3b-9d6d-4893-a4f9-f8c4f89a3f4f" />
<img width="849" height="808" alt="image" src="https://github.com/user-attachments/assets/6c9c16ec-cdf7-45de-9030-a70b96293243" />



_Deliverable 6.  Do the RDP test again, but use incorrect credentials.  Make sure to show that this was a remote login. Include the source address or hostname._

<img width="1096" height="857" alt="image" src="https://github.com/user-attachments/assets/6f26db00-ea26-49b2-935c-35291636b182" />


## Reflection
honestly, i usually just repeat the installer command on the other machine. it definitely got me messed up as the wks01 machine is on **wnidows** instead of the windows group. I should not make that mistake again LMAO
because i dont have a DHCP server. I just set the wks01 machine back to it's static info, as I was temporarily using the jump box as a dhcp server until i didnt need it anymore