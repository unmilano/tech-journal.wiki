## In order to map a network drive in windows, you need to do the following:

### Prerequisites: A drive is created, and can be accessed through the network/dns.

* Open file explorer, and go to the computer tab.
* Select map network drive.
* In the Drive List, Select S:/
* In the folder box, enter the path of the folder that you want access to.
> * To connect every time you sign in to your PC, select Reconnect at sign-in.
* Select Finish

## In order to create a group policy so only users in Sales-Users can see the drive:

* Go to the folder and edit the NTFS permissions (right click the folder and select properties)
* Go to the security tab
* Change the settings so that users cannot read, write, or edit
* add the Sales-Users Group, and add read, write and edit properties.
* You're done!