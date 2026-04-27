# SEC-350 Assessment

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

<img width="687" height="209" alt="image" src="https://github.com/user-attachments/assets/cf6e6ead-ec06-4a11-9355-f8846fda2b81" />


## Deliverable 2.  Screenshot demonstrating port forwarding from your eth0 address on edge01 (10.0.17.XX) to nginx from Traveler similar to the one below.  Also show that your system is named appropriately and that you have a named user.

<img width="556" height="380" alt="image" src="https://github.com/user-attachments/assets/f276a5ad-7528-4c78-8386-2efa040f857d" />


## Deliverable 3.  Screenshot on wazuh that shows an invalid ssh user attempting to login to nginx similar to the one above.
...
## Deliverable 4.  Screenshot from mgmt01 that shows a ssh session to nginx.
<img width="580" height="158" alt="image" src="https://github.com/user-attachments/assets/3088da00-0083-4148-afd3-00309756b62f" />

## Deliverable 5.  Provide a screenshot showing a DMZ-to-WAN drop message where the protocol is TCP, DPT=443 and the Destination is the IP presumably associated with champlain.edu

<img width="743" height="93" alt="image" src="https://github.com/user-attachments/assets/2f83da8a-adfa-48f9-8b2c-96b7ad8e5735" />


## Deliverable 6. Run the following test on wks01:
### ipconfig /release
### ipconfig /renew
### ipconfig /all

Provide a screenshot similar to the one below that shows your DHCP server information similar to the screenshot below.

* note: this was done using jump as the DHCP server as there was no DHCP server to use at this point.

<img width="648" height="547" alt="image" src="https://github.com/user-attachments/assets/db11b6f1-31f7-4c75-8191-3327fe275cc3" />

## Deliverable 7.  On wazuh, display an agent based security event for dhcp.  You should repeat the invalid user test you did earlier.
...
## Deliverable 8.  Demonstrate that you can functionally ssh into jump using an RSA keypair. 
...
## Deliverable 9.  Demonstrate that wks01 can browse to nginx.  Provide a screenshot similar to the one below.
<img width="1033" height="217" alt="image" src="https://github.com/user-attachments/assets/d43e66f9-32f7-4324-ab9d-093fa9169dab" />

## Deliverable 10.  Provide a link to your edge01 configuration on github.  Your firewall will be evaluated for correctness and thoroughness.  Your firewall should be formatted as plaintext using the vyos configuration routine shown below.  This is the only github requirement.

https://github.com/unmilano/tech-journal/blob/main/SEC-350%20FW%20Config.txt