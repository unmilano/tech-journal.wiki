# Lab 1 - Routing and DMZ

### Goal: Install and set up our lab environment.

Simple and basic exercise. Gets us into the rhythm of things.

***

# Prerequisites

* Begin your tech journal.
* Relevant Resources to Remember:
    * all is found on [https://prox01.cyber.local/](https://prox01.cyber.local/)
    * [IP Assignments](https://docs.google.com/spreadsheets/d/1FsDEgq2S_tPUbyH8Mv4sLxWEVsoY4lrN/edit?gid=2000835468#gid=2000835468)
    * [Default Passwords](https://docs.google.com/document/d/1fcpDM_TmJ75yYSKNXb5NnISJD7Dgw01Id0zOl6W3wAw/edit?tab=t.0#heading=h.m87nwp9nkyur)
    * rw **user**: champuser **pass**: <!-- mang0BreaksRecords. -->
    * rw admin **user**: anthonyapostol **pass**: <!-- mang0BreaksRecords. -->
    


let's begin!

# Overview and Checklist

### rw01 - A computer that sits outside the organization's network.
* Add sudo user
* Configure important ip information (ip, mask, gateway, etc)
* Configure ip route to direct certain traffic to the organization's DMZ

### fw01 - A **vyos** router/firewall that connects to the WAN (SEC-350; ISP), DMZ, and LAN networks.
* Add and set adapters in proxmox
* Set hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

### web01 - The organization's Rocky web server in the DMZ.
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Configure important ip information (ip, mask, gateway, etc)
* Set firewall rules
* Configure as web server
* Configure as rsyslog client

### log01 - The organization's Rocky log server (in DMZ for now)
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Configure important ip information (ip, mask, gateway, etc)
* Set firewall rules
* Configure as rsyslog server


## Configuring rw01



## Configuring basic routing on fw01

## Configuring web01

## Configuring fw01 DNS forwarding

## Configuring log01

## Configuring httpd and firewall on web01

## Configuring rsyslog services on log01

___

## Current Network Diagram