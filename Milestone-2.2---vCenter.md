# Milestone 2.2: vCenter

### Goal: Install and set up vCenter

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

## Installing vCenter

### Mount the VCSA ISO - this is good to do first while you do the rest of the install> 
<img width="1375" height="777" alt="image" src="https://github.com/user-attachments/assets/92eb118d-05ed-4533-b8fb-d55db71d02c5" />

### change ipv4 settings with 10.0.17.4 as dns server with anthony.local as domain
<img width="612" height="546" alt="image" src="https://github.com/user-attachments/assets/e32010e6-8c4b-4c1f-9f57-9f14290d996a" />

### ensure connectivity, nslookup to vcenter host
<img width="613" height="160" alt="image" src="https://github.com/user-attachments/assets/908dc72d-7709-4d30-8ed3-2e652820f157" />

### create dns records for vcenter & esxi
(in dc1)
```
Add-DnsServerPrimaryZone -NetworkId "192.168.3.0/24" -ReplicationScope "Domain" -DynamicUpdate "Secure"
Add-DnsServerResourceRecordPtr -ZoneName "3.168.192.in-addr.arpa" -Name "201" -PtrDomainName "ESXI.anthony.local"
```

### set time server settings
just like in sys-350.

<img width="942" height="544" alt="image" src="https://github.com/user-attachments/assets/6bc34a8f-eaa9-453a-8d11-fd784b6db5bb" />

<img width="942" height="544" alt="image" src="https://github.com/user-attachments/assets/06135156-9142-4dd6-95d1-2b7596b7fb2c" />

### mount VCSA iso

mount VCSA iso to xubuntu-wan and connect to vm
<img width="492" height="339" alt="image" src="https://github.com/user-attachments/assets/700de867-3539-491b-9e74-5d003d3b2c5f" />

Then, in xubuntu-wan, navigate to /media/[username]/VMWare VCSA/vcsa-ui-installer/lin64, then run ./installer
* adding --no-sandbox was helpful

<img width="1089" height="637" alt="image" src="https://github.com/user-attachments/assets/c90eb914-d539-44e9-b0c9-d6fde37e8538" />

### run through installer
should look like this
<img width="691" height="628" alt="image" src="https://github.com/user-attachments/assets/842e58cd-bd9c-409b-a6cf-4e5acfa918e6" />

the server config should look like this
<img width="728" height="633" alt="image" src="https://github.com/user-attachments/assets/0b699737-58df-4513-97b9-52b77cfe1624" />

adding the datacenter (480-Devices) to the vcenter vm should look like this:
<img width="493" height="446" alt="image" src="https://github.com/user-attachments/assets/c9c465ed-ce65-4d39-a048-546a4e8411fe" />
