# Milestone 2.1: AD

### Goal: Install and set up a sysprepped windows server 19 baseline.

***

# Prerequisites

* Complete Lab 1.
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Installing Windows Server 2019
Similar to installing xubnutu, we will be doing the following:

Installing the VM to the ESXI host
* Don't forget to **not** enable windows virtualization based security
<img width="692" height="455" alt="image" src="https://github.com/user-attachments/assets/bc613e02-b4c5-4c4d-83ab-bd7a350f0eaa" />



Configuring the VM hardware settings
* Should look like this (2 CPUs, 4GB RAM, 90 GB HDD, on the VM Network, with the ISO in the Disk drive)
<img width="694" height="501" alt="image" src="https://github.com/user-attachments/assets/eb2786e7-5983-4f5f-b761-3f208c438ef3" />



Preliminary Configurations in Windows Server
Unless specified otherwise, all selections will be defaults.

Select standard evaluation
<img width="712" height="531" alt="image" src="https://github.com/user-attachments/assets/846edd0e-8d8b-4193-bf19-bd40c1a8ae2f" />

Select Custom:

<img width="698" height="552" alt="image" src="https://github.com/user-attachments/assets/4d1c6ba0-7280-4a58-9a5e-eec42354fc21" />

Set admin password:
User: Administrator Pass: <!--mang0BreaksRecords.-->

### Install VMware tools
In the host console, click the cog in the top right -> guest OS -> install vmware tools, this mounts to VM, then run in OS.
In most cases the typical selection is fine. 

## Configuring Windows Server 2019

Network Config
* Open Powershell, enter ‘sconfig’
* Select 5: Change to manual windows updates
* Select 9: Change timezone to Eastern
* Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)

Should look like this once complete. Always check to install updates before going forward from here.

<img width="856" height="458" alt="image" src="https://github.com/user-attachments/assets/f5a5d674-0093-434d-b65d-5c64a1ab0b83" />

### Sysprep
Use these commands from here in powershell to sysprep the vm.
[Windows Server 2019 Sysprep](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1)


Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI
Before snapshotting, double check to make sure that your Server19 VM has no MAC address in ESXI
If it does, edit the VM settings, remove network adapter, and readd
Edit VM settings and change CDROM to Host Device (it can remain ‘connected’)
Make sure you’re VM is powered off and take a snapshot, name it ‘Base’

### Windows Server Config
Change the segment to 480-WAN set an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially
Do remember to rename the computer before installing the forest if you didn't set it already.

<img width="608" height="335" alt="image" src="https://github.com/user-attachments/assets/6ec0ed10-4323-4bff-9f08-ef8608ab2751" />
<img width="542" height="277" alt="image" src="https://github.com/user-attachments/assets/5cd1d113-c5a1-444d-8d0d-f83bd423296d" />

Installing ADDS
install using this command
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName anthony.local -InstallDns

```

Installing DNS
* Creating A and PTR entries for:
    * vcenter.yourname.local at 10.0.17.3
    * 480-fw as 10.0.17.2
    * xubuntu-wan at 10.0.17.100
    * dc1 (just PTR needs to be added) at 10.0.17.4

install dns using this command:
```
Install-WindowsFeature -Name DNS -IncludeManagementTools
```

creating A entries:
```
Add-DnsServerResourceRecordA -Name vcenter.anthony.local -ZoneName anthony.local -IPv4Address 10.0.17.3
Add-DnsServerResourceRecordA -Name 480-fw -ZoneName anthony.local -IPv4Address 10.0.17.2
Add-DnsServerResourceRecordA -Name xubuntu-wan -ZoneName anthony.local -IPv4Address 10.0.17.100
```

* this had the unfortunate side affect of naming the dns record **vcenter.anthony.local.anthony.local**. Next time change the name to just the hostname (vcenter)
creating reverse zones/PTR entries:
```
Add-DnsServerPrimaryZone -NetworkId "10.0.7.0/24" -ReplicationScope "Domain" -DynamicUpdate "Secure"
Add-DnsServerResourceRecordPtr -ZoneName "7.0.10.in-addr.arpa" -Name "3" -PtrDomainName "vcenter.anthony.local"
Add-DnsServerResourceRecordPtr -ZoneName "7.0.10.in-addr.arpa" -Name "2" -PtrDomainName "480-fw.anthony.local"
Add-DnsServerResourceRecordPtr -ZoneName "7.0.10.in-addr.arpa" -Name "100" -PtrDomainName "xubuntu-wan.anthony.local"
Add-DnsServerResourceRecordPtr -ZoneName "7.0.10.in-addr.arpa" -Name "4" -PtrDomainName "dc.anthony.local"
```

remote desktop
```
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

install dhcp services
    * this is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7)
    * create a dhcp scope from 10.0.17.101-150
    * router should be 10.0.17.2
    * dns server should be 10.0.17.4
    * make sure to create a named domain admin (yourname-adm.yourlastname.local)

dhcp install in powershell
```
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Add-DhcpServerInDC
Add-DhcpServerv4Scope -StartRange 10.0.17.150 -EndRange 10.0.17.200 -SubnetMask 255.255.255.0 -Name "dhcp"
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2 -DnsServer 10.0.17.4
```

domain admins in powershell, create new user then add to domain admins
```
New-AdUser -SamAccountName anthony-adm -UserPrincipalName "anthony-adm@anthony.local" -Name "anthony-adm" -GivenName "anthony-adm" -Enabled $true
Set-ADAccountPassword -Identity anthony-adm -Reset -NewPassword (ConvertTo-SecureString "mang0BreaksRecords." -AsPlainText -Force)
Add-AdGroupMember -Identity "Domain Admins" -Members anthony-adm
```


