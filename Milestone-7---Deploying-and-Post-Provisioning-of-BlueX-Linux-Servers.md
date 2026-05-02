# Milestone 7: Deploying & Post Provisioning of BlueX Linux Servers

### Goal: deploy 5 linux servers

***

# Prerequisites

* Complete Lab 5
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Creating Rocky Base VM

Install the vm like you would any vm. Be sure to note of the stuff that will slow you down:
* Don't forget about thin provision
* use this to sysprep the machine [Rocky Sysprep](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh)

## DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

## Post Provisioning Rocky-1-3 with Ansible

## Post Provisioning Ubuntu 1-2 with Ansible