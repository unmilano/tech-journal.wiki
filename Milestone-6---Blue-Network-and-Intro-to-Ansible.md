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

These commands stop and start vms, respectively
```

function Start-MyVM {
    param(
        [string]$VMName
    )
    Start-VM -VM (Get-VM -Name $VMName) | Out-Null
    Write-Host "Started VM: $VMName"
}

function Stop-MyVM {
    param(
        [string]$VMName
    )
    Stop-VM -VM (Get-VM -Name $VMName) -Confirm:$false | Out-Null
    Write-Host "Stopped VM: $VMName"
}

```

This code sets the network of different interfaces of a VM
```
function Set-Network {
    param(
        [string]$VMName,
        [string]$AdapterName,
        [string]$NewNetworkName
    )

    $adapter = Get-NetworkAdapter -VM (Get-VM -Name $VMName) | Where-Object { $_.Name -eq $AdapterName }
    
    if ($adapter) {
        Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName $NewNetworkName -Confirm:$false
        Write-Host "Changed $AdapterName on $VMName to $NewNetworkName."
    }
    else {
        Write-Host "Error: Adapter $AdapterName not found on $VMName."
    }
}
```


## Ansible Ping
using the demo as an example. 
this has the important code on it. It is a test to see if it can ping the declared host while also attempting to ssh to it. When it fails the password was purposely not typed in, and when it succeeds, it is just the password going through.
The vyos configuration is interesting, everything after the ip is just a hostsvariable; simply attached to that particular host.

```ansible vyos -m ping -i inventories/fw-blue1-vars.txt --user vyos --ask-pass```
<img width="1557" height="615" alt="image" src="https://github.com/user-attachments/assets/c71cdc70-df21-49f1-ad10-633b620d0dc0" />
