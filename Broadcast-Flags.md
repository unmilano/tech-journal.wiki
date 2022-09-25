Broadcast flags are a function in DHCP request and reply packets that specifies how they should transmit the corresponding packet (request packets specify replies and vice versa). 

You can configure this portion of DHCP using set dhcp relay broadcast-flag-replies in the CLI.


* "If the broadcast flag is set in the DHCP request packet, using the set dhcp relay broadcast-flag-replies command causes DHCP relay and DHCP relay proxy to broadcast DHCP reply packets to clients."

* "If the broadcast flag is not set in the DHCP request packet, using the set dhcp relay broadcast-flag-replies command causes DHCP relay and DHCP relay proxy to use the layer 2 unicast transmission method to send DHCP reply packets using the client’s layer 2 (MAC) address and layer 3 (IP) unicast address."


“TechLibrary.” _Using the Broadcast Flag Setting to Control Transmission of DHCP Reply Packets - Technical Documentation - Support - Juniper Networks,_ https://www.juniper.net/documentation/en_US/junose15.1/topics/task/configuration/dhcp-relay-broadcast-flag.html. 