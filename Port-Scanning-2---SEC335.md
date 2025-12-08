# Assignment 2.2 - Port Scanning 2

### Task: You've been given a windows host, turn it on and it will get an IP address on SEC335-WAN in the same range (10.0.17.0/24) as your kali box. Make sure you change the password for champuser (or add a new administrator account and disable/delete champuser).

***

let's begin!

## Deliverable 1:
Provided a screenshot that displayed the following:
* Determine your Windows 10 IP address (.131 in the example)
* Ping Windows 10 from Kali (it should fail)
* Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!
* Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address
* nmap against tcp/9999
* results indicate filtered
* display your wireshark capture, there should be an ARP request (this is how the host was found, not ICMP!)

<img width="425" height="256" alt="image" src="https://github.com/user-attachments/assets/3fb8c1cb-7bae-49d6-b43a-81b5ba4fe054" />
<img width="1261" height="392" alt="image" src="https://github.com/user-attachments/assets/3472d301-c780-48c1-b68c-c43891fe499b" />
<img width="612" height="557" alt="image" src="https://github.com/user-attachments/assets/adb4a168-2e70-4e57-96d8-31174499a27b" />



## Deliverable 2:
Enabled Remote Desktop on windows PC, then conducted an nmap scan against the rdp tcp port in the kali system.
<img width="692" height="539" alt="image" src="https://github.com/user-attachments/assets/99515f3e-6e05-4fc9-b82c-9a599025b271" />
<img width="549" height="254" alt="image" src="https://github.com/user-attachments/assets/4a475be2-48c6-48e5-88a2-678bd5c30cc0" />


## Deliverable 3:
Initiated an RDP session to the Windows box. Also provides command usage and syntax as a reminder.
<img width="625" height="122" alt="image" src="https://github.com/user-attachments/assets/af44b2bf-bc3f-44d3-a7d8-6e1061fb6842" />
<img width="1103" height="595" alt="image" src="https://github.com/user-attachments/assets/0e730d27-6abf-44b5-afdf-7693a498a491" />


## Deliverable 4:
Added the -sV flag to the previous nmap scan against rdp on windows 10.
<img width="798" height="228" alt="image" src="https://github.com/user-attachments/assets/4a03e090-578b-4849-bcff-7847ecc5cab0" />


## Deliverable 5:
Replaced -sV with -A to attempt to derive more information on the host and exposed service.
* note: OS detection output is not very accurate at all
* note: rdp-ntlm-info script provides a lot of info.
<img width="879" height="545" alt="image" src="https://github.com/user-attachments/assets/74d646c3-11b1-4fad-9966-ff5ec0037413" />


## Deliverable 6:
Ran an nmap scan against the windows 10 system, targeting ctp ports 1-6000.
<img width="556" height="195" alt="image" src="https://github.com/user-attachments/assets/1108878f-00a6-42de-9e50-2791bbc1ad3e" />

## Deliverable 7:
Turned on file and print sharing on the windows machine, and rescanned ports 1-6000
<img width="647" height="482" alt="image" src="https://github.com/user-attachments/assets/3afc8363-531a-4d0c-aa8d-3a46134ce388" />
<img width="566" height="245" alt="image" src="https://github.com/user-attachments/assets/a90b443e-4068-45e5-bb1f-a07ffc67d1e3" />

## Deliverable 8:
Used the same command using **-Pn** to run a version scan on any successfully discovered ports.
<img width="548" height="247" alt="image" src="https://github.com/user-attachments/assets/1c9c287d-9849-48a7-9cb5-d998531802a4" />


## Deliverable 9:
Increased the output using **-A** to run OS detection, version detection, script scanning, and traceroute against the exposed ports.
<img width="1256" height="543" alt="image" src="https://github.com/user-attachments/assets/b4b733dd-78c8-4771-87f2-aab43dc2ec9a" />
<img width="939" height="248" alt="image" src="https://github.com/user-attachments/assets/86eca09a-1a4d-4ceb-bb6e-26599a66e3d3" />



## Deliverable 10:
[[Nmap Commands and Usage - SEC-335]]

***

# Reflection

This lab took a little bit, but most of the work was researching the man page in nmap, to better describe it's functionality.