# **Lab 4: DHCP Configuration**

## Goals:

* Learn how to manually configure a DHCP server
* Learn how to install and use SSH software

## Things to know:

* [[SSH]]
* [[DHCP]]
* [[DHCP Lease]]
* Bonus: [[Linux File Permissions]]
* Bonus: [[Securing SSH]]
* Deliverable 5:
> * [[Transaction ID]]
> * [[Broadcast Flags]]
> * [[The 4 Key DHCP Messages]]

## The Lab

### How to SSH via PuTTy

* Install your preferred version of PuTTy
* Open the program
* Type in the hostname or IP address at the top row (you can also place it in the bottom row and save it so you don't have to type it all out next time)
* Click open or load based on the method you used
* Now log in to your preferred credentials and you're in!

### Installing DHCP (In Linux [CentOS])

* Install DHCP (sudo yum install dhcp)
* Press yes to any prompts that come up (there will be one)

### Configuring DHCP

it's best to stay in root for this. a lot of DHCP configuration requires it

* To change the config file you need to edit it. type in vi /etc/dhcp/dhcpd.conf
* in this file you need to type the following:
> * subnet 10.0.5.0 netmask 255.255.255.0 {
> > * option routers 10.0.5.2;
> > * option subnet-mask 255.255.255.0;
> > * option domain-name "name.local";
> > * option domain-name-servers 10.0.5.5;
> > * range 10.0.5.100 10.0.5.150
* make sure to save and quit

### Starting DHCP Services

again, stay in root.

* type in systemctl start dhcpd
> * if this doesn't work, make sure to restart your device once you type in this command
> * also, to have the DHCP service start up on startup, type in systemctl start dhcpd. very important

### Configuring the Firewall to allow DHCP requests

* type in firewall-cmd --list-all
> * this is short description of all the firewall's function in your linux device.
* in order to add the DHCP service to this firewall, type: firewall-cmd --add-service=dhcp --permanent
> * the permanent modifer is important, as if you don't put it in you'll have to type in the code every time you want DHCP in the firewall
* now, type in firewall-cmd --reload to reload the service, and activate the DHCP properties for the firewall

### Adding DHCP to your windows device in the same network

make sure to be an admin

* go into control panel
* then click network and internet
* then click network and sharing center
* then click change adapter settings
* right click the internet adapter that's currently being used, then select properties
* click Internet Protocol Version 4 and click properties
* check the circles that state "Obtain an Ip address/DNS server address automatically"
* done
