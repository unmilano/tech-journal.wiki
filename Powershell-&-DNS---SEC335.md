# Assignment 3.1 - Powershell & DNS

### Task: Create a powershell script that takes a network prefix and the dns server to use (one of the cyber.local dns servers).

***

let's begin!

## Deliverable 1:
Provide a screenshot showing the program run against the foster subnet (In my cases, the code resolved in freeman machine being displayed the most often.
<img width="462" height="344" alt="image" src="https://github.com/user-attachments/assets/23b028cc-5937-4c55-b391-8262435d06a3" />


## Deliverable 2:
Provide a link to the code used in order to execute deliverable 1:
```bash
# dns-resolver.ps1
# Usage: .\dns-resolver.ps1 192.168.3 192.168.4.5

$Subnet = $args[0]
$DnsServer = $args[1]

1..254 | ForEach-Object {
    $ip = "$Subnet.$_"
    $result = Resolve-DnsName -Name $ip -DnsOnly -Server $DnsServer -Type PTR -ErrorAction Ignore
    if ($result.NameHost) {
        "$ip $($result.NameHost)"
    }
}
```
