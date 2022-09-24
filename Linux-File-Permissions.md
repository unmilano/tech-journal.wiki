## How to create groups, and add group members

* In order to create a group, go into the linux CLI, preferably as root, and type in "groupadd groupname"
* To add members to a group, type in "usermod username -aG groupname"
* you're done!

## How to adjust the rwx directory (absolute form method)

* In order to change the rwx directory of a file, start by going to the directory of the file/directory
* Now, use "chmod xyz fileordirectory"
> * the XYZ in the command refers to the read, write and execute applications to the owner (X) group (Y) and the world (Z) of the file. What you put in the file are numbers ranging from 0-7.
> * These numbers are treated as follows:
> > * 1 is defined as execute
> > * 2 is defined as write
> > * 4 is defined as read
> * you combine these numbers using binary logic (513 means that the owner can read and execute, the group can only execute, and the world can read and write.  

## How to adjust file permissions for groups and users

* You can use different commands for groups and users, respectively
* To change the ownership of a file or a directory to a specific group, then type in "chgrp group fileordirectory"
* To change the ownership of a file or a directory to a specific user, thentype in "chown username fileordirectory"