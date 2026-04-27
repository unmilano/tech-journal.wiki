# Lab 7 - Assessment Prep

### Goal: 
***

# Prerequisites

* Complete Lab 6
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->

## Deliverable 1.  Nginx:  Screenshot showing the current user's group (id command) and a successful ping from nginx to champlain.edu similar to the one below.  The user should be a member of the sudo group. (Note, this is before your firewall zones are active)

## Deliverable 2.  Screenshot demonstrating port forwarding from your eth0 address on edge01 (10.0.17.XX) to nginx from Traveler similar to the one below.  Also show that your system is named appropriately and that you have a named user.

## Deliverable 3.  Screenshot on wazuh that shows an invalid ssh user attempting to login to nginx similar to the one above.

## Deliverable 4.  Screenshot from mgmt01 that shows a ssh session to nginx.

## Deliverable 5.  Provide a screenshot showing a DMZ-to-WAN drop message where the protocol is TCP, DPT=443 and the Destination is the IP presumably associated with champlain.edu

## Deliverable 6. Run the following test on wks01:
### ipconfig /release
### ipconfig /renew
### ipconfig /all

Provide a screenshot similar to the one below that shows your DHCP server information similar to the screenshot below.

## Deliverable 7.  On wazuh, display an agent based security event for dhcp.  You should repeat the invalid user test you did earlier.

## Deliverable 8.  Demonstrate that you can functionally ssh into jump using an RSA keypair. 