# Milestone 7.2: HyperV Automation Continued

### Goal: Create a handful of commands to automate the process of usefull processes in hyper-V.

***



# Prerequisites

* Complete Lab 6.
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**

let's begin!

***
## Code Here:
```bash
# ============================================
# Hyper-V Virtual Machine Management Script - SYS-350 - Anthony Apostol
# ============================================

# Display information for all virtual machines
function Get-AllVirtualMachines {
    Get-VM | ForEach-Object {
        $_ | Select-Object -Property `
            Name, `
            State, `
            @{Name='IPAddresses'; Expression={($_.NetworkAdapters).IPAddresses}}, `
            HardDrives, `
            @{Name='MemoryAssignedMB'; Expression={$_.MemoryAssigned / 1MB}}, `
            Uptime, `
            Status
        Write-Host "----------------------"
    }
}

# Retrieve details for a specific virtual machine
function Get-SpecificVirtualMachine {
    $targetVM = Read-Host "Enter VM name to search for"
    
    Get-VM -Name $targetVM | ForEach-Object {
        $_ | Select-Object -Property `
            Name, `
            State, `
            @{Name='IPAddresses'; Expression={($_.NetworkAdapters).IPAddresses}}, `
            HardDrives, `
            @{Name='MemoryAssignedMB'; Expression={$_.MemoryAssigned / 1MB}}, `
            Uptime, `
            Status
        Write-Host "----------------------"
    }
}

# Start a virtual machine
function Start-VirtualMachine {
    $targetVM = Read-Host "Enter VM name to power on"
    Get-VM $targetVM | Start-VM
}

# Stop a virtual machine
function Stop-VirtualMachine {
    $targetVM = Read-Host "Enter VM name to power off"
    Get-VM $targetVM | Stop-VM
}

# Create a checkpoint for a virtual machine
function New-VirtualMachineCheckpoint {
    $targetVM = Read-Host "Enter VM name to create a snapshot"
    $vm = Get-VM $targetVM
    
    $checkpointName = Read-Host "Enter snapshot name"
    $vm | Checkpoint-VM -SnapshotName $checkpointName
}

# Restore a virtual machine to a previous checkpoint
function Restore-VirtualMachineCheckpoint {
    $targetVM = Read-Host "Enter VM name to revert to a snapshot"
    $vm = Get-VM $targetVM
    
    $checkpointName = Read-Host "Enter snapshot name"
    $vm | Restore-VMSnapshot -Name $checkpointName
}

# Modify virtual machine CPU and memory configuration
function Set-VirtualMachineResources {
    $targetVM = Read-Host "Enter VM name to configure"
    $vm = Get-VM $targetVM
    
    # Check if VM is running
    if ($vm.State -eq "Running") {
        $stopConfirm = Read-Host "VM must be stopped to change resources. Stop VM now? (y/n)"
        
        if ($stopConfirm -eq "y") {
            Stop-VM $targetVM -Force
            Write-Host "VM stopped successfully"
        } else {
            Write-Host "Resource configuration cancelled"
            return
        }
    }
    
    # Configure CPU
    $cpuCount = Read-Host "Enter number of virtual processors (current: $($vm.ProcessorCount))"
    if ($cpuCount -match '^\d+$' -and [int]$cpuCount -gt 0) {
        Set-VMProcessor -VMName $targetVM -Count ([int]$cpuCount)
        Write-Host "CPU count set to $cpuCount"
    }
    
    # Configure Memory (in MB)
    $memoryMB = Read-Host "Enter memory in MB (current: $($vm.MemoryStartup / 1MB))"
    if ($memoryMB -match '^\d+$' -and [int]$memoryMB -gt 0) {
        $memoryBytes = ([int]$memoryMB * 1MB)
        Set-VMMemory -VMName $targetVM -StartupBytes $memoryBytes
        Write-Host "Memory set to $memoryMB MB"
    }
    
    Write-Host "`nResource configuration complete!"
    $startConfirm = Read-Host "Would you like to start the VM? (y/n)"
    
    if ($startConfirm -eq "y") {
        Start-VM -Name $targetVM
    }
}

# Execute a command on a virtual machine
function Invoke-VirtualMachineCommand {
    $targetVM = Read-Host "Enter VM name to execute command on"
    $vm = Get-VM $targetVM
    
    # Check if VM is running
    if ($vm.State -ne "Running") {
        Write-Host "VM is not running. Cannot execute commands on a stopped VM."
        $startConfirm = Read-Host "Would you like to start the VM? (y/n)"
        
        if ($startConfirm -eq "y") {
            Start-VM -Name $targetVM
            Write-Host "Waiting for VM to start..."
            Start-Sleep -Seconds 5
        } else {
            Write-Host "Command execution cancelled"
            return
        }
    }
    
    # Get credentials for the VM
    Write-Host "`nEnter credentials for the VM"
    $username = Read-Host "Username"
    $securePassword = Read-Host "Password" -AsSecureString
    $credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
    
    # Get the command to execute
    $command = Read-Host "`nEnter PowerShell command to execute"
    
    # Execute the command
    try {
        Write-Host "`nExecuting command on $targetVM..."
        $result = Invoke-Command -VMName $targetVM -Credential $credential -ScriptBlock {
            param($cmd)
            Invoke-Expression $cmd
        } -ArgumentList $command
        
        Write-Host "`n--- Command Output ---"
        $result | Out-String | Write-Host
        Write-Host "--- End Output ---`n"
    }
    catch {
        Write-Host "Error executing command: $_" -ForegroundColor Red
    }
}

# Display interactive menu and process user selection
function Show-ManagementMenu {
    Write-Host "`n========================================" -ForegroundColor Cyan
    Write-Host "  Hyper-V Management Menu" -ForegroundColor Cyan
    Write-Host "========================================" -ForegroundColor Cyan
    Write-Host "[1] Get all VMs"
    Write-Host "[2] Search for a specific VM"
    Write-Host "[3] Power on a VM"
    Write-Host "[4] Power off a VM"
    Write-Host "[5] Create a snapshot"
    Write-Host "[6] Revert to a snapshot"
    Write-Host "[7] Change VM CPU and Memory"
    Write-Host "[8] Execute command on a VM"
    Write-Host "[9] Exit"
    Write-Host "========================================" -ForegroundColor Cyan
    
    $selection = Read-Host "Enter your choice"
    
    switch ($selection) {
        1 { Get-AllVirtualMachines }
        2 { Get-SpecificVirtualMachine }
        3 { Start-VirtualMachine }
        4 { Stop-VirtualMachine }
        5 { New-VirtualMachineCheckpoint }
        6 { Restore-VirtualMachineCheckpoint }
        7 { Set-VirtualMachineResources }
        8 { Invoke-VirtualMachineCommand }
        9 { exit }
    }
}

# Main execution loop
while ($true) {
    Show-ManagementMenu
}


```


<img width="527" height="346" alt="image" src="https://github.com/user-attachments/assets/e12944d7-462d-4f3d-81f1-ac1bcef8793e" />

## Deliverable 1 & 2.  Develop two “read-only” functions (functions that retrieve data but don’t modify files or VM state at all) that
Gives you a summary view of VMs with information about IPs, PowerState, Name
Allows you to acquire detailed information about a given VM.  Pick 5 items of information that would be useful. 


### Information on all VMS

<img width="1043" height="747" alt="image" src="https://github.com/user-attachments/assets/3cb3f73b-a336-44d1-a905-536b690ceeeb" />

### Retrieving details on a particular VM

<img width="839" height="370" alt="image" src="https://github.com/user-attachments/assets/08a6886e-bc9b-4037-a891-ee7d66468835" />


## Deliverable 3-8.  Develop the following actions that can be taken against a filtered set of VMs.  Usually these can be paired without too much difficulty.  The code for poweron and poweroff is quite similar.  Here are some functions you can include.

### Starting a VM

<img width="867" height="653" alt="image" src="https://github.com/user-attachments/assets/54caa7a4-fb81-4c90-93f2-03a6b06417ad" />

### Stopping a VM

<img width="1048" height="687" alt="image" src="https://github.com/user-attachments/assets/8ecdd53a-cc18-41c1-ad20-706cb32a52dd" />

### Creating a snapshot for a VM

<img width="979" height="662" alt="image" src="https://github.com/user-attachments/assets/7a01af63-38c2-4f6e-bc14-8f04ae6ef9fa" />

### Restoring a VM to a previous snapshot

<img width="979" height="662" alt="image" src="https://github.com/user-attachments/assets/38cf06c5-53af-4896-925e-32ed5499035f" />

### Modifying a VM's CPU and RAM config

<img width="620" height="446" alt="image" src="https://github.com/user-attachments/assets/1facf93a-3e8b-4ab3-bce1-ea669f2d62cb" />

### Executing a command on a VM

<img width="1000" height="303" alt="image" src="https://github.com/user-attachments/assets/8f1f54b2-8235-4fe6-8d82-09e923ded39c" />

***

## Reflection

