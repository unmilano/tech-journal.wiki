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


powershell (devin method didnt work)
```
# Download the Microsoft repo key and package
wget -q https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install -y powershell

Write-Host $PSVersionTable
```

powercli
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```
## Clones

cloning script
```
pwsh
Connect-VIServer -Server "192.168.3.201"
$vm = Get-VM -Name "<name of the vm you want to clone>"
$snapshot = Get-Snapshot -VM $vm -Name "<name of the base snapshot from before>"
$vmhost=Get-VMHost -Name "192.168.3.201"
$ds = Get-DataStore -Name "super2"
$linkedname = "{0}.linked" -f $vm.name
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "<name of the base>" -VM $linkedvm -VMHost $vmhost -Datastore $ds
$newvm | New-Snapshot -Name "Base"
$linkedvm | Remove-VM
```

## Forgot to show linked machines + DHCP address pickup in video so it's here!
<img width="1526" height="743" alt="image" src="https://github.com/user-attachments/assets/a673d1e7-a956-4e8a-9e99-4d2ac7055a76" />
