# **Lab 6: Server Core / Remote Administrator Tools**

## Goals:

* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
* Connect to the new server FS01 from AD02 using RSAT and add File Services.


## Things to know:

* [[sconfig]]
* [[RSAT]]
* [[netsh]]
* [[Shares (Windows Server)]]
* Deliverable 5:
> * **[[Mapping The S:/ Drive]]**

## The Lab

### FS01 Network Config

Make sure you can log in. (Username, password, cabled, etc)

* In the command line, type in sconfig
* Before we do anything, lets change our hostname. Press 2 (Computer Name)
* Lets start with network settings. Press 8 (Network Settings).
* Set your network adapter address(1), your DNS server(2), and you're done.
* now return to main menu (4)
* and restart (13)

### Using RSAT to Manage FS01 via AD02

* In AD02 (Server manager, add the File Server Resource Manager Tools) through the roles and features wizard.
* Add FS01 to all servers
> * right click the all servers tab
> * enter the hostname
> * apply and ok and you're done!

### Creating a share in the server manager

* In server manager, go to the bottommost tab and go into shares.
* Right-click the area and press new share
* Choose the SMB Quick Share option.
* Choose the fs01 server, and leave the Select by volume options alone.
* Create a share named Sales, & take note of the Local and Remote paths to the share.
* Next & Finish the remaining Configure Share Settings.
* For Customized Permissions, assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share.