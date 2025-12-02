# Labs

## Lab 3-3 DHCP Server in PT

To create a DHCP pool:

* Turn on the service
* You will need to set the following
  * Default Gateway
  * Starting IP address
  * Subnet Mask
  * Starting # of Users
* When complete, make sure to click add when you're done!
<img width="788" height="758" alt="image" src="https://github.com/user-attachments/assets/cb41b7e6-648c-4a74-86ec-eff2efa71625" />

To assign the ip helper address to machines
* go into a routing switch
* enable, then conf t
* interface vlan ### (this will be done for every vlan)
* ip helper-address {static IP of DHCP server}
* exit and repeat for all vlans!


## Lab 4-1 Small Enterprise Lab

Using PUTTY:
Check these configurations. They should be good most of the time, unless stated otherwise, or in a lab.
<img width="481" height="466" alt="image" src="https://github.com/user-attachments/assets/436c336c-f5fc-4667-81c5-19d98e4fd7ba" />

In this screen, ensure that the serial line's name is changed to match the one listed in Device Manager. Also, ensure that the connection type is set to serial.

<img width="497" height="496" alt="image" src="https://github.com/user-attachments/assets/0301ca0e-9f6c-4588-927d-b6ec79811606" />


## Lab 5-1: Network in PT

In the DNS tab, set a hostname and IP for each IP you would like to host via DNS
<img width="765" height="728" alt="image" src="https://github.com/user-attachments/assets/cbd8cede-f387-4bf4-8d2c-84e40daf91a1" />

To automatically allow for DHCP clients to access DNS and hostnames via DNS:
* go into a routing switch
* enable, then conf t
* create an ip pool (#ip dhcp pool [pool_name])
* set a network (#network [ip of network, subnet mask])
* set a default gateway (#default-router [default gateway])
* set a dns server (#dns-server [dns_server_ip])
