# Milestone 6: Blue Network & Intro to Ansible

### Goal: add to 480-utils and install ansible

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

## BlueX Networking
more code + explaining! not my best work but it does help my understand the processes of it all more. Code by [dylpall](https://github.com/dylpall/SEC480/blob/main/modules/480-utils.psm1). All code used today is primarily for review. Not for use.
This code creates a virtual switch and portgroup, displays and creates new switch information
```
function New-Network {
    param(
        [string]$SwitchName,
        [string]$PortGroupName
    )

    $vmhost = Get-VMHost
    New-VirtualSwitch -VMHost $vmhost -Name $SwitchName -NumPorts 128
    New-VirtualPortGroup -VirtualSwitch (Get-VirtualSwitch -Name $SwitchName) -Name $PortGroupName
    Write-Host "Created Virtual Switch '$SwitchName' and Port Group '$PortGroupName'."
}
```

IP grabber; also grabs and displays hostname, vm-name, and MAC address, if possible.
```
function Get-IP {
    param(
        [string]$VMName
    )

    $vm = Get-VM -Name $VMName
    $hostname = $vm.Guest.Hostname
    $ip = $vm.Guest.IPAddress[0]
    $mac = (Get-NetworkAdapter -VM $vm)[0].MacAddress

    #Write-Host "VM: $VMName"
    Write-Host "Hostname: $hostname"
    Write-Host "IP Address: $ip"
    Write-Host "MAC Address: $mac"
}

```


## blueX-fw and more utility functions




## Ansible Ping


