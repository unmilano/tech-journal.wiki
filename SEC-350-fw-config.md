dont forget to **commit, and save!**

## FW01
```
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description ANTHONY-DMZ
set interfaces ethernet eth2 description ANTHONY-LAN
set interfaces ethernet eth0 address 10.0.17.110/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to web01"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to web01"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow packets back from DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name LAN-to-DMZ default-log
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent communications"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow packets back from LAN to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN to WAN all connections"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow packets back from WAN to LAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow 80/tcp from LAN to web01"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 21 description "Allow 22/tcp from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow packets back from DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow packets back from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
et nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 20 description "SSH->JUMP NAT"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to JUMP"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name DMZ-to-WAN rule 999 source address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 21 action accept
set firewall ipv4 name WAN-to-DMZ rule 21 description "allow SSH from WAN to NGINX'
set firewall ipv4 name WAN-to-DMZ rule 21 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 21 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 21 destination port 22
commit
save
exit
```

## FW-MGMT
```
configure
set interfaces ethernet eth1 description SEC350-MGMT
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
set protocols rip interface eth0
set protocols rip network `172.16.200.0/28`
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow 1514,1515/tcp from LAN to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-WAN rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-WAN rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-WAN rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 21 description "Allow 22/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 21 action accept
set firewall ipv4 name LAN-to-MGMT rule 21 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 21 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 21 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow packets back from LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'
set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ all connections"
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow packets back from MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
commit
save
```