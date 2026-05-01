# Milestone 4: PowerCLI and Linked Clones

### Goal: Install powershell and powercli on xubuntu-wan and extract the base vms from dc1 xubuntu and vyos

***

# Prerequisites

* Complete Lab 3
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## PowerShell PowerCli

install ansible and powershell
* using [Devin Paden's Git](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/)

Ansible
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```


powershell
```
sudo snap install powershell --classic
pwsh

Write-Host $PSVersionTable
```

## Clones


