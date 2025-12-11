# Labs

## Lab 8-1 OSPF PT Activity

We are using OSPF to build routing tables - no static routes are needed
* Remember - routing configuration is a multi-step process
   * Turn on routing (multi-layer switches only)
       * enable + conf t
       * Router(config)#**ip routing**
   * Create ospf instance
       * Router(config)# **router ospf [instance_number]**
   * Configure instances to advertise all directly connected networks
       * (for each network...)
       * #(config-router) **[network] [network_address] wildcard_mask area [area_number]**
       * network address means network address, not static IP address.

## Lab 9-2 Build a Network Challenge 2- BGP

* BGP routing for ISPs, Partner, Customer and external Foster 202
* Define router instance
    * router bgp AS_Number_for_Router
* Identify peers 
    * (config-router) neighbor ip_of_peer remote-as as-number_of_peer
* Advertise Networks within that AS
    * Example: (config-router) network 10.10.52.0 mask 255.255.255.0
    * 192.168.1.0/30 and 192.168.2.0/30 are in AS 1010
    * 192.168.3.0/30 and 192.168.4.0/30 are in AS 2054
