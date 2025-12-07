# Activity 2.1 - Host Discovery

### Task: In this activity, you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques, beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work _with_ your teammates to come up with the solution, but you will execute the solution in your own environment and submit your own results as deliverables.

***

let's begin!

## Deliverable 1:

Provided a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

<img width="573" height="283" alt="image" src="https://github.com/user-attachments/assets/20629e4f-5732-4460-bf8c-89960c915617" />

## Deliverable 2:

Created a script to ping in the range of 10.0.5.2 - 10.0.5.50 - outputted a list of "up ip addresses" into a file called sweep.txt.

```bash
for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip > /dev/null && echo "10.0.5.$ip" >> sweep.txt; done
```

## Deliverable 3:

Created a script to ping in the range of 10.0.5.2 - 10.0.5.50 - outputted a list of "up ip addresses" into a file called sweep.txt, all in fping instead.

```bash
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep.txt
```

## Deliverable 4:

Used nmap's -sn switch to scan 10.0.5.21, reporting that it is up, then captured that exchange on wireshark.
<img width="585" height="275" alt="image" src="https://github.com/user-attachments/assets/6887db5e-5cea-4e4e-b452-ffff700930f5" />


## Deliverable 5:

When looking through the complete capture in Wireshark, there are a handful of differences between **nmap \-sn, and ping/fping**. When you use ping or fping, you see a single ICMP packet for the number of times you ping. There isn’t any transaction other than the device sending out a signal to its destination. When you use nmap \-sn, multiple packets are executing multiple different tasks, namely the usage of ICMP, TCP, and ARP. It usually comes in a predictable sequence: ICMP, TCP SYN 443, TCP ACK 80, ICMP Timestamp.

## Deliverable 6:

Used this command to execute a function similar to deliverables 2 and 3, using nmap -sn.

```bash
sudo nmap -n -sn 10.0.5.2-50 -oG - | grep "Up" | cut -d " " -f 2 > sweep3.txt
```

***

# Reflections

This lab went pretty smoothly. Always open a capture with wireshark before doing any network related deliverables and close only when the transaction is complete, whenever that may be.
