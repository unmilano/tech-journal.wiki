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

### Linux Domain Join

* using yum install realmd 
> * sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
* join the domain
> * realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
* use realm list to check if the process worked
* proceed



