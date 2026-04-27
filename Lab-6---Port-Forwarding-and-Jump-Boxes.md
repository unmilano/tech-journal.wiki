# Lab 6 - Port Forwarding and Jump Boxes

### Goal: 
***

# Prerequisites

* Complete Lab 5
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->

## Remove static route from rw01 to DMZ
We are going to delete the static route to the DMZ network

<img width="456" height="61" alt="image" src="https://github.com/user-attachments/assets/ca0e53ce-4b37-4661-8dff-ab5aba4f30b2" />


_Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network._
<img width="702" height="445" alt="image" src="https://github.com/user-attachments/assets/9770dc6e-0259-43a0-a75c-b382f3a54929" />



## Port Forwarding
create a NAT destination rule for port 80 traffic, so that it will be forwarded to web01
```
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
et nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

_Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address._

<img width="477" height="154" alt="image" src="https://github.com/user-attachments/assets/8a2f6ab6-44ce-450c-a1bf-9ab409e61670" />


## The Jump Box
The jump box is intended to be deployed for the external web admin to use for the web server.

* set network device (DMZ)
* set ip information
    * dont forget ```sudo netplan apply```!
* set hostname
    * dont forget ```sudo hostnamectl set-hostname jump-anthony```
* create named admin user
* set ssh configuration

<img width="821" height="418" alt="image" src="https://github.com/user-attachments/assets/e704f004-9c9b-427a-8fb1-d813763bfaeb" />

<img width="583" height="208" alt="image" src="https://github.com/user-attachments/assets/aff05f02-4ea3-46af-92ec-0457471ae7f7" />

<img width="630" height="344" alt="image" src="https://github.com/user-attachments/assets/08606c50-d9a1-4372-9382-15c52e901c6d" />

<img width="335" height="179" alt="image" src="https://github.com/user-attachments/assets/900ea702-5801-491e-9f52-4003de2edee0" />

_Deliverable 3.  Configure jump to have the following characteristics_
_Network: DMZ Network_
_IP Address: 172.16.50.4/29_
_hostname: jump-yourname_
_Create named user sudo’er account_
_Provide a screenshot similar to the one below that shows the IP address, and a curl to jump's nextdoor neighbor, web01_


<img width="828" height="376" alt="image" src="https://github.com/user-attachments/assets/1f867569-45d5-4d5d-8908-fcd35ff204e5" />




## Firewalls and SSH

Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.
Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

<img width="616" height="208" alt="image" src="https://github.com/user-attachments/assets/d6812dc0-17db-4e40-bda1-bc0cac57605e" />

## Key Generation on rw01
...
## Passwordless User on jump
creating user with no password
after creating new user:

```
sudo passwd -d <user>
```

in our case, it will be **anthony-nopwd**

<img width="633" height="419" alt="image" src="https://github.com/user-attachments/assets/086e52b9-2982-4b85-822b-b3dcd5b259ca" />


## Port Forward TCP/22 -> Jump
create a port forward for 22/tcp and redirect to jump
```
set nat destination rule 20 description "SSH->JUMP NAT"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```
allow SSH from WAN into JUMP on WAN-to-DMZ
```
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to JUMP"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
```
verify that traffic is allowed back

## Create an account for the internal admin
created sudo'd admin user to manage jump via ssh
best practice is to make another one, I already have an admin account made, but this is what it would look like otherwise
```
sudo adduser anthony-adm
sudo usermod -aG sudo anthony-adm
```

## Wazuh agent on Jump
installing wazuh on jump

pull the deb package to mgmt01
```
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb
```
scp the package to jump
```
scp wazuh-agent_4.7.5-1_amd64.deb laura-adm@172.16.50.4:/home/laura-adm
```
install the package
```
sudo dpkg -i wazuh-agent_4.7.5-1_amd64.deb
sudo apt-get install -f
sudo nano /var/ossec/etc/ossec.conf
```
make sure to put the address here. forgot for a bit here.
<img width="636" height="472" alt="image" src="https://github.com/user-attachments/assets/ca12beae-e422-4201-b9c6-1217f9520a67" />


start wazuh-agemnt
```
sudo systemctl start wazuh-agent 
sudo systemctl enable wazuh-agent
sudo systemctl status wazuh-agent
```
_Deliverable 5.  Figure out how to install the wazuh agent on jump.  Note, you can pull the deb package down to mgmt01, scp it to jump and then execute the installation command against the agent installation package.  In this way, you don't have to open up the DMZ-to-WAN firewall.  Provide a screenshot showing the successful registration of your jump server's agent._
<img width="1051" height="697" alt="image" src="https://github.com/user-attachments/assets/fffef429-04e0-4397-970b-04b89629746f" />

## Reflection
Most if not all the issues in the lab were mostly due to forgetting basic aspects of the lab. For instance, I forgot to put the manager address in the .conf file for the jump box, and it stumped me for a while. I also did have some trouble installing ssh keys for windows, and dropped that deliverable for time. I'll definitely come back to it when i have this setup again on my own time.


## Network Diagram
<img width="708" height="401" alt="image" src="https://github.com/user-attachments/assets/86e5ecb4-7ae6-4eea-9342-a134ac163c45" />


