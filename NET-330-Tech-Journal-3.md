# Labs

## Lab 6-1 Static NAT

Setting NAT interfaces

to configure a NAT interface you need to:
* go into config (enable, conf t)
* define hostname
* then look at the interface for the port / serial number
* set the ip address and subnet mask
* in some cases you can change the clock rate and the bandwidth
* dont forget no shutdown
* exit


To create a static NAT:

Define the "inside" and "outside" on your NAT interfaces

**Example**
* (config)#interface fastEthernet 0/0
* (config-if)#ip nat inside
* (config-if)#exit
* (config)#interface serial 0/0/0
* (config-if)#ip nat outside
* (config-if)#exit

Then create a static rule for your NAT

**Example**
(config)#ip nat inside source static [host ip address] [nat IP address]

## Lab 6-2 NAT PAT

How to configure PAT

Set inside and outside interfaces for your ethernet and serial ports (in lab6-1)

create an IP address pool, setting a name and a range of IPs to use, under a specific network mask.

* (config)#ip nat pool [name] [ip address range beginning] [ip address range end] netmask [netmask]

create an access-list that defines which internal IP's can use the public IP pool test

* (config)#access-list 1 permit [target internal IPS] [reverse net mask]

assigning pool and access rule, allowing ips from access list "X" can be translated to a PAT IP from the "Y" pool when going from "inside", to "outside"

* (config)#ip nat inside source list [list number/name, "X"] pool [pool name, "Y"] overload


