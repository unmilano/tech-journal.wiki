# **Lab 7: Apache Lab**

## Goals:

* Setup web01
* Install httpd
* Configure httpd
* Join web01 to AD domain

## Things to know:
* [[Linux Domain Join]]
* [[Apache and firewall-cmd installation]]

## The Lab

### SSH Security

This is a security measure meant to prevent remote logins as root.

* Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file.
* Restart sshd, logout, and login to reenable sshd, and proceed as usual
> * if sshd is not working make sure to start and enable it beforehand.

### Running Apache

* install httpd using yum
* use systemctl to enable and start httpd.
> * make sure that the device is now on the domain by now.
> * if you're interested in testing out if this works try looking up httpd://hostname

### PHP

* install using yum as usual
* start, enable and restart
* you can now use and edit PHP files and work them into your website


