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


Adding anthony.local Domain Admins to the vCenter Administrators group