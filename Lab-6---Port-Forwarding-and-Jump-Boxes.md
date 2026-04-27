# Lab 6 - Port Forwarding and Jump Boxes

### Goal: 
***

# Prerequisites

* Complete Lab 5
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    * vyos admin **user**: vyos **pass**: <!-- Ch@mpl@1n!25 -->

## Remove static route from rw01 to DMZ
We are going to delete the static route to the DMZ network

<img width="456" height="61" alt="image" src="https://github.com/user-attachments/assets/ca0e53ce-4b37-4661-8dff-ab5aba4f30b2" />


_Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network._
<img width="702" height="445" alt="image" src="https://github.com/user-attachments/assets/9770dc6e-0259-43a0-a75c-b382f3a54929" />



## Port Forwarding
create a NAT destination rule for port 80 traffic, so that it will be forwarded to web01
```
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
et nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

## The Jump Box

## Firewalls and SSH

## Key Generation on rw01

## Passwordless User on jump

## Port Forward TCP/22 -> Jump

## Create an account for the internal admin

## Wazuh agent on Jump