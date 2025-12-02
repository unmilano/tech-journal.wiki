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
(config-if#interface fastEthernet 0/0
(config-if)#ip nat inside
(config-if)#exit
(config)#interface serial 0/0/0
(config-if)#ip nat outside
(config-if)#exit

Then create a static rule for your NAT

**Example**
(config)#ip nat inside source static [host ip address] [nat IP address]

## Lab 6-2 NAT PAT

Commands to configure PAT with explanation so you can do it in future!

