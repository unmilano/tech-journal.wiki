# Lab 5 - Wazuh WAF

### Goal: Prepare a web application firewall for wazuh
***

# Prerequisites

* Complete Lab 4
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->


## WAN-to-DMZ
Any established connections from dmz to wan are allowed back throught the wan to dmz firewall

```
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow packets back from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
```

## DMZ-to-WAN
just-in-case rule for any software updates, can disable as needed.

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```


## Installing Mod-security

_Deliverable 1.  Restart httpd on web01.  Provide two screenshots similar to the ones below that shows that the security2_module is loaded._
* Couldn't find logs for it, but proved that modsecurity is installed.
<img width="951" height="102" alt="image" src="https://github.com/user-attachments/assets/8dba783e-5e90-4c00-8c29-da229ae5ebda" />


## Testing ModSecurity