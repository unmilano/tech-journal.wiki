# Assignment 2.1 - Port Scanning 1

### Task: You will not always have tools on target, so a few other methods using native commands will also be introduced.

***

let's begin!


## Deliverable 1:

Provided a screenshot that showed the interplay of TCP flags during the setup and teardown of a TCP connection.

<img width="560" height="382" alt="image" src="https://github.com/user-attachments/assets/3d29f284-c2af-4c8b-baca-d1c5c52a0312" />


## Deliverable 2:

script i used:
```bash
#! /bin/bash

hostfile=$1
portfile=$2
echo “host,port”
  for port in $(cat $hostfile); do
    for port in $(cat $portfile); do
      timeout .1 bash -c “echo >/edv/tcp/$host/$port” 2>/dev/null &&
    done
done
```

<img width="326" height="52" alt="image" src="https://github.com/user-attachments/assets/712dcb16-fa5a-41b1-9edc-76285d34a636" />


## Deliverable 3:

**/dev/tcp/hostip/tcpport** isn’t exactly a file that we can directly target in Kali, but if targeted, it allows for direct network communication using TCP. In that sense, it is a **pseudo-device** file, meaning it doesn’t **physically** exist in the filesystem, but can operate using commands and functions in Bash to interact with TCP connections.

## Deliverable 4:

Provided a screenshot showing my nmap output using **sudo nmap 10.0.5.31**

<img width="580" height="253" alt="image" src="https://github.com/user-attachments/assets/6d73e6ea-c0da-4170-ac18-10606af2c0bd" />


## Deliverable 5.

With sudo
<img width="578" height="213" alt="image" src="https://github.com/user-attachments/assets/603d8424-5b69-46d3-bdd7-7a0af39edbe7" />

Without sudo
<img width="578" height="255" alt="image" src="https://github.com/user-attachments/assets/e2dfa92c-82e8-4080-bf2a-c2aef9326fcd" />


## Deliverable 6:

The difference between the two Wireshark captures is that with sudo, Nmap can create raw packets, meaning that Nmap can create any packet it needs to resolve the nmap as best as it can. Without sudo, nmap is limited to TCP connect scans, as it must complete the full three-way handshake using SYN, SYN-ACK, and ACK. TCP connections need to be completely established, then torn down for each port scanned without sudo.

## Deliverable 7:

Provided a screenshot of Wireshark showing the results of an nmap of 10.0.5.31 using the **\-Pn** flag.

<img width="577" height="287" alt="image" src="https://github.com/user-attachments/assets/b39c666f-67b0-40ea-86e4-b6ee26e400aa" />
