before we install apache we need to add ports 80 and 443 to the firewall.

* * firewall-cmd --zone=public --add-port=55555/tcp --permanent
> * 55555 is an example, throw in 80 and 443 as needed
* then use firewall-cmd --reload and you're good!

* install httpd using yum
* use systemctl to enable and start httpd.
> * make sure that the device is now on the domain by now.
> * if you're interested in testing out if this works try looking up httpd://hostname