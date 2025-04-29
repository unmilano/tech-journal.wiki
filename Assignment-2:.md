# **Lab 1: Network Management**


## The Lab

### Deliverable 1

* When outputting the values using snmpwalk, make sure to use the ones from fw01
* example command: snmpwalk -Os -c SYS265 v2c fw01-anthony system

### Deliverable 2

* in a new configuration file in /etc/snmp/snmpd.conf input the following:
* - com2sec myNetwork 10.0.5.0/24 SYS265
* - group myROGroup v2c myNetwork
* - view all included .1 80
* - access myROGroup "" any noauth exact all none none
* using the same command from deliverable 1 see what happens

### Deliverable 3

* query snmp information using the command. no notes here just type it in as shown
* snmpwalk -Os -c SYS-265 -v2c ad01-anthony system

### Deliverable 4

* type in tcpdump -i ens192 port 161 -c10 -AAA to begin tcpdump session
* all you need to find is SYS265 in there. "Remember, anyone in a position to grab packets between nmon01 and the target can see this string."