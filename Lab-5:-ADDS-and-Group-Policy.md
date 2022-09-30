# **Lab 5: ADDS and Group Policy**

## Goals:

* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.

## Things to know:

* [[Active Directory]]
* [[Organizational Unit]]
* [[Group Policy]]
* [[Computer Settings v. User Settings]]
* Deliverable 4:
> * **[[Assessment Plan]]**

## The Lab

### OU Structure

If you want to create an organizational unit, do the following

* In active directory users and computers, right-click your local organizational unit (in our case anthony. local) mouse over new > then click organizational unit
* name it and you're done

Adding users, groups, and computers

* Right-click your new OU (in this case SYS255) and mouse over new > then click user, group, or computer
* you're done!
> * remember that these objects should be in their respective type folder. organization is key

Adding users to a group

* Go into your group's folder with your groups.
* right-click the group you want to add your users into, then click properties
* Click the Members tab, then click add
* In the text box, type in the name of the user you want to add, (not case sensitive)
* Confirm, press the Apply or OK button, and you're all good!


### Group Policy Structure

Navigating GPM

* Go to tools in server manager, and click group policy management
* The structure is the same as the active directory, but the intention is different; you are supposed to set the rules of how accounts work in your network.

Creating a User Policy

* right-click an OU (in our case sys255) and click create a new group policy. you can name it whatever.
> * To add a security filter you right click the user policy, then you click add in the scope tab, then the security groups that you're are interested in.

Editing security filter settings in the User policy

* In the user settings policy properties page, go to the delegation tab
* Click the group you want to change
* There is a another box with checkboxes corresponding the proper filters and access options.
* check the boxes you want and you're golden! Make sure to apply and or press OK after.
