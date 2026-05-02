# Milestone 9: Blue.local

### Goal: deploy adds services to the BLUE1-LAN server.
***

# Prerequisites

* Complete Lab 7
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Server Linked Clone & Static IP
Once DC-blue1 is installed, and in the LAN network, execute the ansible playbook

set windows ip script by [hasan hashim](https://github.com/hasanhashim1/NET-SEC-SYS-480/blob/main/Milestone%209%20-%20Blue1.local/Lab.md). Purely for review.
This function:
1. Requests the user to enter the VM name, 
2. Proves its existence, if not error message is found, and asks the user to try again
3. Prompts the user to enter in network information
4. Obtains password as securestring, then converts to plain text for the rest of the script to function
5. Use netsh to set the ip address and dns server
6. Deploy the config script to the vm

```
function Set-IP {
    # Asking the user for the VM name
    $VMName = Read-Host "Enter the name of the VM"
    $VM = Get-VM -Name $VMName

   
    if ($VM -eq $null) {
        Write-Host "VM not found. Please check the name and try again."
        return
    }

    # Prompt for other necessary details
    $IPAddress = Read-Host "Enter the IP Address"
    $SubnetMask = Read-Host "Enter the Subnet Mask"
    $Gateway = Read-Host "Enter the Gateway"
    $DNSServer = Read-Host "Enter the DNS Server"
    $Username = Read-Host "Enter the Username"
    $Password = Read-Host "Enter the Password" -AsSecureString

    # Convert the SecureString password to plain text
    $PlainTextPassword = (New-Object System.Net.NetworkCredential -ArgumentList "", $Password).Password

    # Build the script to configure the network settings
    $ScriptText = @"
netsh interface ip set address name="Ethernet0" static $IPAddress $SubnetMask $Gateway 1
netsh interface ip set dnsservers "Ethernet0" static $DNSServer primary
"@

    # Execute the script inside the VM
    Invoke-VMScript -VM $VM -ScriptText $ScriptText -GuestUser $Username -GuestPassword $PlainTextPassword -ScriptType Bat
}
```
To confirm that this is all set run ```ipconfig /all```

## ADDS Deployment over Ansible
Adds deployment (script also by [hasan hashim](https://github.com/hasanhashim1/NET-SEC-SYS-480/blob/main/Milestone%209%20-%20Blue1.local/DC-playbook.yml)). Purely for review purposes only.
```
- hosts: 10.0.5.5
  vars_prompt:
    - name: admin_password
      prompt: "Enter the local administrator password"
      private: yes

  tasks:
    - name: Set local administrator password
      win_user:
        name: Administrator
        password: "{{ admin_password }}"
        update_password: on_create

    - name: Set the hostname
      win_hostname:
        name: dc-blue1

    - name: Reboot after hostname change
      win_reboot:

    - name: Create a new forest and domain
      win_domain:
        dns_domain_name: BLUE.local
        safe_mode_password: "{{ admin_password }}"
      register: domain_install

    - name: Reboot after domain creation
      win_reboot:
        test_command: 'exit (Get-Service -Name DNS).Status -ne "Running"'
        shutdown_timeout: 600
        reboot_timeout: 600

    - name: Add DNS server forwarder
      win_shell: |
        Add-DnsServerForwarder -IPAddress "10.0.5.2"


    - name: Add user 'deployer' to Domain Admins
      win_shell: |
        Add-ADGroupMember -Identity "Domain Admins" -Members "deployer"


    - name: Create OU structure
      win_shell: |
        New-ADOrganizationalUnit -Name "blue1" -Path "DC=BLUE,DC=local"
        New-ADOrganizationalUnit -Name "Accounts" -Path "OU=blue1,DC=BLUE,DC=local" 
        New-ADOrganizationalUnit -Name "Groups" -Path "OU=blue1,DC=BLUE,DC=local"
        New-ADOrganizationalUnit -Name "Computers" -Path "OU=blue1,DC=BLUE,DC=local"
        New-ADOrganizationalUnit -Name "Servers" -Path "OU=Computers,OU=blue1,DC=BLUE,DC=local"
        New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Computers,OU=blue1,DC=BLUE,DC=local"
```
To confirm that this is all set run the following:
```
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=\*)' -SearchBase 'OU=BLUE1,DC=BLUE,DC=LOCAL' | Format-Table Name
```