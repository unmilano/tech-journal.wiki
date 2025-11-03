# Milestone 5.1: Automation Part 1

### Goal: Learn how to use Python code in order to automate our builds and configs.


***

# Prerequisites

* Complete Lab 3.
* Create Snapshots of all VMs for a safety net for this milestone (we do not want to do milestone 3 again)
* Relevant Resources to Remember:
    * [SYS350 Network Assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **root** password: <!-- 1.Cyber.Local!! -->
    * MGMT user: **champuser** password: <!-- password -->
    * Domain Admin user: **admin** password: <!-- mang0BreaksRecords. -->
         * Domain User: **deployer** password: <!-- 1.Cyber.Local!! -->
         * Domain Admin: **anthony-adm** password: <!-- mang0BreaksRecords. -->
    * vCenter local user: administrator@vsphere.local password: <!-- 1.Cyber.Local!! -->
    * BACKUP/WEB user: **anthony** password: <!-- password -->

let's begin!

## Helpful Resources

* [Python program with menu tutorial](https://youtu.be/63nw00JqHo0)
* [Instructor Demonstration of interactive login using pyvmomi](https://drive.google.com/file/d/1-QIQEg7N-aRdrejQRKwOO5uYOdnlOtYA/view?usp=sharing)
* [Code/Functionality Demonstration](https://drive.google.com/file/d/1AE6b5MCmPp2fxQoV0qTbgG4ODwbp8YQo/view?usp=drive_link)
* [pyvmomi tutorial using vCenter objects in code](https://vthinkbeyondvm.com/pyvmomi-tutorial-how-to-get-all-the-core-vcenter-server-inventory-objects-and-play-around/)

## Prerequsites
**you should be on your mgmt box!!**

things that should be done:
* install pyvmomi
* install visual studio to mgmt1
* setup chrome remote desktop to your labs


install dependencies for pyvmomi
    * python3-pip **sudo apt install python3-pip**
    * wheel **pip3 install wheel**
    * pyvmomi **pip3 install pyvmomi**
    * pyvim **pip3 install pyvim**

install visual studio on mgmt1

* vscode **sudo snap install code --classic**
* in my case I had to download the .deb file on their website and manually download that using apt get
<img width="602" height="65" alt="image" src="https://github.com/user-attachments/assets/49bb3906-bcee-49fd-bd92-b63aa1b62353" />


setup chrome remote desktop on mgmt1
* go to remotedesktop.google.com/support
* click the remote support tab on the left, then click ready 

Deliverable 1.  Figure out how to clone your course git repository.  Open the base directory in visual studio code(1), and cover in your video demo with a view similar to the screenshot below that shows a terminal with your mgmt1 IP address(2)

<img width="1158" height="718" alt="image" src="https://github.com/user-attachments/assets/aaca894b-625e-448e-8c50-8e4e9557dd8c" />



## Interactive session

Deliverable 2.  Demo  your own interactive session with vcenter via pyvmomi.  Print out an element of the aboutInfo object.  Similar to the one below.
    * need passw variable and sslContext parameters

https://github.com/user-attachments/assets/6960a5d2-db58-4c97-a9ce-6f1ac4740716

## Python program
Deliverable 3.  Provide a link to a short video that clearly demonstrates that you've met the following requirements. I’ve used a Chrome extension called [Screencastify ](https://chromewebstore.google.com/detail/screencastify-screen-vide/mmeijimgabbpbgpdklnllpncmdofkcpn?hl=en&pli=1)that works well for those looking for recording options. Some are more comfortable with OBS, whatever works.
Ensure you share this video with your instructor. Your video must be captured at a legible quality for code on screen and must have voice. Talk through the demonstration of all deliverables/requirements and your python program.  Provide a very brief walkthrough of the python code you wrote in the execution of this milestone, explain what the code is doing. See demo video and all resources at the top of this document. Do research where necessary.

* Requirement 1: Read your vmware username and vcenter hostname from a file.

* Requirement 2: Provide data from your current pyvmomi session.  This must include DOMAIN/username, vcenter server and your source IP address.
    * Pull the domain/username and source ip from the connection information and vcenter_server can be the variable you read from your configuration file.

* Requirement 3:  Create a search function that filters all vms in vcenter by name. If no filter is added, return all VMs

[Script Demonstration Video for Requirement 3](https://drive.google.com/file/d/18dQzejJzStnLgPQVix1fA5JDu9DIGiIR/view?usp=drive_link)
[Script Explanation  for Requirement 3](https://drive.google.com/file/d/1AGz1NbALQqgs_M_Jvwn4oKY_hj6lexnC/view?usp=drive_link)
* Requirement 4: Requirement 4:  For each VM returned, provide the following meta-data
    * VM Name
    * Power State
    * Number of CPUs
    * Memory in GB
    * IP Address (don't forget to add vmware tools to pf and any other "on" system that does not have an IP address returned.

***


[Video for Requirement 4](https://drive.google.com/file/d/1AGz1NbALQqgs_M_Jvwn4oKY_hj6lexnC/view?usp=drive_link)

## Reflection


## Things I learned
