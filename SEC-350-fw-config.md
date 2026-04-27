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

exit
```

## FW-MGMT
```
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
```