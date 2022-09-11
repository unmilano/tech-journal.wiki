# **Lab 2: Server 2019, ADDS and DNS**

## Goals:

* Learn to work in Windows Server 2019
* Configure a Domain Name Server (DNS) and a directory lookup service (active directory)
* Configure Windows Server such that it will provide domain name and active directory services

## Things to know:

* [[DNS]]
* [[ADDP]]
* [[Windows Server 2019]]

## The Lab

### Server 2019 Configuration

Before turning on the virtual machine, make sure that the network adapter is the LAN selection with your name on it.

* **Step 1: Host and Network Configuration**
> * Turn on server manager (type in server manager in windows search)
> * make sure to set your IP address, network mask, default gateway, and the DNS
> * go into powershell and test if you are able to ping something

* **Step 2: Installing ADDS and DNS**

> * Open server manager, go to the manage menu, then select add roles and features
> * Use the default configuration until you reach Server Roles
> * Select Active Directory Domain Services
> * Proceed through the wizard as usual
> * Select the restart destination server option, and select yes no the confirmation dialog

* **Step 3: Promotion**

> * After installing ADDS, click the flag with the warning sign on it, then go to promote this server to a domain controller.
> > * Make sure you have set the hostname before moving forward with promoting this system.
> * In the deployment configuration wizard, we are going to begin by creating a new forest, and changing our name to whatever we want it to be
> * Add a DSRM password and proceed as usual, selecting through the defaults
> > * Save this password. It will be very important if everything went horribly wrong.

*

