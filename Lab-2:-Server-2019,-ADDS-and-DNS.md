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

* **Step 4: Adding DNS**

> * Go into the Ethernet settings and readjust the DNS, it will be 127.0.0.1, which will redirect connections directly back to the computer, which we don't want.
> * Go into DNS manager (in server manager, go into the DNS tab and select DNS manager)
> * Go to the Forward Lookup Zone Tab (on your own device; AD01)
> * Go to the forest you made (firstname.local in our case)
> * Right-click the folder and select New Host (A or AAAA)
> * Add a host, their IP address, and select create associated (PTR) record

* Its a similar process for Reverse DNS:
> * First right click on Reverse lookup zones
> * click New Zone
> * Go through the wizard, select defaults / primary zone
> * type in the proper network id (the network you're currently in; 10.0.5.xxx)
> * add PTRs for Reverse DNS (add host, IP, create PTR)

* **Step 5: Creating Domain Users**

> * In server manager, right-click on your server name, and select Active Directory Users and Computers
> * go to your domain user's folder, and right click on the Users folder.
> * click new > user
> * Add their first and last name, full name, user logon name, their domain, and password
> > * Uncheck user must change password at next login

* Making a domain user an admin
> * right click the user and click add to a group
> * on the bottom text box type in Domain Admins and click Check Names
> * then select Ok

* **Step 6: Preparing and joining a device into a domain**
* Preparing a device to add to a domain
> * go into that workstation and change the DNS into the the DNS address of the domain (in our case 10.0.5.5)
> * test this by pinging the hostname, and the firewall

* Joining a device into a domain:
> * On the workstation, go into control panel
> * go into system and security, then click the icon
> * Click system properties on the right hand side
> * click change in the computer name tab
> * In Member Of, change the domain to the name of your domain
> * Log in with the credentials of the user account you made earlier

