# Milestone 3: vCenter SSO

### Goal: Setting up Updates and SSO

***

# Prerequisites

* Complete Lab 2.2.
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## SSO Integration

Synching the time server on the AD environment

* In Windows CMD (run as admin), type in net stop w32time
* Then type in w32tm /config /syncfromflags:manual /manualpeerlist:"0.pool.ntp.org, 1.pool.ntp.org"
* Then type in w32tm /config /reliable:yes to verify w32tm as a reliable time source
* Start the service by typing in net start w32time
* type in w32tm /config /update to apply the changes

Adding anthony.local SSO as default

add your domain to the vcenter client
<img width="981" height="621" alt="image" src="https://github.com/user-attachments/assets/997edca9-da3b-43f5-9daa-dabad0fe55ce" />

then reboot (using server manager, ip:5480)
<img width="948" height="594" alt="image" src="https://github.com/user-attachments/assets/86601f5b-d923-49b1-b97c-758a3e8f4309" />

add the domain to identity sources in domain
<img width="973" height="320" alt="image" src="https://github.com/user-attachments/assets/3f3cc8fa-d040-4bb8-b50b-a3d47c258717" />


Adding anthony.local Domain Admins to the vCenter Administrators group

after adding the domain, go to groups tab in users and groups
<img width="985" height="567" alt="image" src="https://github.com/user-attachments/assets/932bd7ed-7c73-464e-9332-69e622de397b" />

click administrators then add members
<img width="224" height="233" alt="image" src="https://github.com/user-attachments/assets/661f2472-8348-4c5b-8eb8-efbbf5584689" />

then add domain users!
<img width="738" height="451" alt="image" src="https://github.com/user-attachments/assets/896efeef-89e6-4fb4-93fb-d3323df9c802" />
