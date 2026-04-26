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
_Deliverable 2.  Provide a screenshot showing that you can get to web01 from rw01.  Make sure you show you are on rw01 (hostname).  Depending on the default rules, modsecurity may not allow you to browse by IP.  If this happens, figure out how to allow IP's in urls._
<img width="667" height="260" alt="image" src="https://github.com/user-attachments/assets/ead855d6-f940-449d-b6d1-dde5b6c3b108" />
_Deliverable 3.  Use the php webshell to execute a command like ifconfig, hostname or whoami.  Provide a screenshot showing remote code execution like the one below.  You may need to be explicit about the path of the commands you wish to run._
* doesnt show in browser, google chrome assumes its a virus
<img width="955" height="240" alt="image" src="https://github.com/user-attachments/assets/7561242c-bbd4-43d1-b327-c0c70ff46a57" />

Deliverable 4: provide a screenshot that shows what happens when you attempt to run the following command within your webshell.
<img width="519" height="140" alt="image" src="https://github.com/user-attachments/assets/666eefe4-c60d-4d2c-a0fe-5d6a78bbf4cb" />

Deliverable 5. Find the error or warning associated with Deliverable 4 in the apache error_log. Provide a screenshot.
<img width="1310" height="135" alt="image" src="https://github.com/user-attachments/assets/3162c991-70d2-4766-9f35-e2937f768f3c" />


