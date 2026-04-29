# Lab 11 - Zeek

### Goal: Install and use Zeek. have fun!
***

# Prerequisites

* Complete the Assessment
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->

## Zeek Prep
give mgmt01 dmz and mgmt network adapters and set ip to new ips, and change hostname

<img width="666" height="525" alt="image" src="https://github.com/user-attachments/assets/72aad376-0a1c-4945-b35c-33bd3a60625c" />

double checking so that mgmt01/zeek can access internet
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "temp rule for internet"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
```

### DNS/Firewall
create new lookup zone for mgmt02

<img width="577" height="442" alt="image" src="https://github.com/user-attachments/assets/93dcfeab-ff65-4bbc-af8a-2cc73064877a" />
<img width="814" height="600" alt="image" src="https://github.com/user-attachments/assets/7eb970bc-791e-445c-8082-1fb1f5e5404f" />
<img width="991" height="687" alt="image" src="https://github.com/user-attachments/assets/faeb1b31-251e-4c61-92ff-d6e091fd8df3" />

firewall commands to allow port 123 for dmz hosts (NTP)
```
set firewall ipv4 name DMZ-to-WAN rule 40 description "Allow UDP 123: NTP"
set firewall ipv4 name DMZ-to-WAN rule 40 action accept
set firewall ipv4 name DMZ-to-WAN rule 40 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 40 protocol tcp
```

### NTP
use the following commands to install the npt package and have it start on boot.

```
sudo apt update
sudo apt install ntp -y
sudo systemctl enable ntp
sudo systemctl start ntp
sudo systemctl status ntp
```

_Deliverable 1.  Provide a screenshot similar to the one below that shows_
_You have given Zeek a hostname and a named sudoer user_
_You can ping google.com_

<img width="997" height="666" alt="image" src="https://github.com/user-attachments/assets/48e017ef-40e4-40ec-9eeb-07878fb078ea" />

## Zeek Install
install zeek with this:
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek
```
when going through first steps:
* Select the LocalOnly config if prompted
* Restart services if prompted
* Zeek is located in /opt/zeek

<img width="680" height="475" alt="image" src="https://github.com/user-attachments/assets/531bea86-25af-465a-a87a-40e2cb495356" />

### node.cfg
move the original node file and create a new one:
```
sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
```

<img width="666" height="553" alt="image" src="https://github.com/user-attachments/assets/33d83fd1-cc2e-4418-b347-d05c069247f8" />


### other configurations

<img width="698" height="528" alt="image" src="https://github.com/user-attachments/assets/2f392907-8380-43fe-8f57-7b0a3e231dd2" />

<img width="653" height="526" alt="image" src="https://github.com/user-attachments/assets/edfb01fe-aad2-4587-a1dc-c8271a9181d9" />

<img width="642" height="540" alt="image" src="https://github.com/user-attachments/assets/db108cb7-2a4a-459b-9272-b5b36e16c0da" />

### root pathing
this is needed so that zeek can execute all its actions efficiently as it needs root access.
```
sudo su
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
source /root/.profile
echo $PATH
```

<img width="624" height="136" alt="image" src="https://github.com/user-attachments/assets/989c7f2a-28f0-4e8f-90ee-ef305e6fe803" />

add this to ~/.bashrc
```
export PATH=$PATH:/opt/zeek/bin
```

<img width="675" height="520" alt="image" src="https://github.com/user-attachments/assets/9797fd28-be89-4450-b7c3-20e9f51bea28" />

## Zeek Logs
deploy zeek.
```
sudo /opt/zeek/bin/zeekctl deploy
sudo /opt/zeek/bin/zeekctl status
```
_Deliverable 2.  The following console session shows how to use zeekctl to "deploy" a new configuration.  Deploy your configuration and provide a screenshot showing the successful deployment similar to the one below._
<img width="568" height="287" alt="image" src="https://github.com/user-attachments/assets/048773b1-718c-47e2-b856-729cf1f63307" />
<img width="588" height="153" alt="image" src="https://github.com/user-attachments/assets/86e5114f-cb24-455b-80e0-99ae18177394" />

_Deliverable 3.  Provide a screenshot that shows the entry of your dns lookup’s in the [dns.log](https://docs.zeek.org/en/lts/logs/dns.html) file similar to the one below. In this case, you are seeing WKS1 DNS lookups going through LAN and out to the internet._

<img width="1296" height="275" alt="image" src="https://github.com/user-attachments/assets/af4a6cc4-a2f7-4342-8151-1af01170efc3" />

_Deliverable 4.  Using the [http.log](https://docs.zeek.org/en/lts/logs/http.html), you should also be able to find the web host you went to (unless it was cached).  Provide a screenshot similar to the one below._
<img width="1271" height="78" alt="image" src="https://github.com/user-attachments/assets/1099ee79-aa7d-428e-a9b8-82bd96123cc1" />

Deliverable 5.  Examine the http log for related traffic, provide a screenshot similar to the one below 
<img width="1274" height="64" alt="image" src="https://github.com/user-attachments/assets/34ab68c0-c844-4561-a760-034b5f8acf36" />

Deliverable 6.  Examine the [ssh.log](https://docs.zeek.org/en/lts/logs/ssh.html) for related traffic, provide a screenshot similar to the one below.  Notice how much information about the source and destination hosts are captured.
<img width="1295" height="59" alt="image" src="https://github.com/user-attachments/assets/0d94fcd8-41af-497a-a22e-8475836296d7" />


Deliverable 7.  Examine the [RDP.log](https://docs.zeek.org/en/lts/logs/rdp.html) and provide a screenshot similar to the one below.
<img width="1276" height="77" alt="image" src="https://github.com/user-attachments/assets/13abcbb0-67c6-4814-9e65-ecc036a69c3e" />

## Reflection
Lab took a bit longer than i thought but all is well. Found that declaring sudo and the entire path for zeekctl was better than just declaring zeekctl when deploying.

https://github.com/unmilano/tech-journal/blob/main/SEC-350%20FW%20CONFIG%20ZEEK.txt

## network diagram
<img width="782" height="426" alt="image" src="https://github.com/user-attachments/assets/6d489810-6dc5-4de5-81b0-3c05cae3021b" />
