## We need to configure DHCP on a server that needs to provide dhcp (on windows).

Prerequisites: Enterprise Admin account, one active directory server, one open windows server (already "inside" the ADDP server)

### Step 1. Install DHCP on your server of choice.

* In server manager, go into add roles and features
* Continue until you choose the server you install DHCP into
* Install DHCP into the server of choice
* You're done!

### Step 2. Configure DHCP on the server

* Go into the dhcp server, as an enterprise admin, and type Add-DhcpServerv4Scope -Name "Internal" -StartRange X.X.X.X -EndRange X.X.X.X -SubnetMask 255.255.255.0 where the start range, end range, and subnet mask are your choosing.
* To set the dhcp server to the DNS, type in this after Set-DhcpServerv4OptionValue -ScopeID "Internal " -DNSServer X.X.X.X where the address is the IP address of the DNS server.