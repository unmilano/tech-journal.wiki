# Labs

## Lab 2-1 Subnet Design

### Cisco Modes

**Enable**

Typically looks like _Router#_

In this mode, you can:
View full configurations (show running-config)
Run powerful diagnostic commands
Enter configuration mode
Reload/reboot the device
But you still cannot change the configuration yet.


**Configure Terminal ("Conf T")**

Typically looks like _Router(config)#_

In this mode, you can change the router’s configuration, such as:
Setting IP addresses
Creating VLANs
Setting passwords
Creating access lists
Configuring routing protocols

### Creating VLANS

To create a VLAN on a cisco switch:

You need to create the vlan itself:
* **router(config)# vlan (number)**

Then you need to assign the vlan to some ports
* **router(config)#interface GigabitEthernet0/1**
 switchport mode access
 switchport access vlan 10

### Setting access and trunk ports

in an interface, set the port to trunk mode
* **router(config)#switchport mode trunk**

then enable vlans
* **switchport trunk allowed vlan add 40**

### Configuring interfaces in ranges

you might need to go into a port/multiple ports on the switch
* **router(config)# interface range FastEthernet 0/x-y (lets you configure multiple ports at one time)**