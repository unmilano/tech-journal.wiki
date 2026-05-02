# Milestone 5: 480 Utils

### Goal: automate the work we've done so far

***

# Prerequisites

* Complete Lab 4
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Install vscode on xubuntu-wan as well as the powershell extension
* needed to add the microsoft gpg repo to install but otherwise successful install!
```
pwsh
sudo apt install code
```

## Connect your Github for source control
installing git
```
  pwsh
  sudo apt install git
  git config --global user.name "your_name"
  git config --global user.email "anthony.apostol@mymail.champlain.edu"
  git config --list
```


installing GIT Desktop
```
sudo wget https://github.com/shiftkey/desktop/releases/download/release-3.1.1-linux1/GitHubDesktop-linux-3.1.1-linux1.deb
ls
sudo dpkg -i GitHubDesktop-linux-3.1.1-linux1.deb
```

configuring user identity
```
Set name
git config --global user.name

set email
git config --global user.email

verify configuration
git config --global --list
```

**Connecting github account to VS Code. (In some cases, this isn't necessary, but for now,  I need it to be done this way, as I cant link in via cli.)**

Installed GitHub Extension (if needed)
* Opened Extensions (Ctrl+Shift+X)
* Searched for: "GitHub Pull Requests and Issues"
* Installed extension by GitHub

Signing into GitHub
* Clicked Accounts icon in bottom-left corner
* Selected Sign in to sync settings
* Choose Sign in with GitHub
* Browser opened for GitHub authentication
* Authorized VS Code to access GitHub
* Returned to VS Code (should show GitHub username)

## Build a module skeleton as described [here](https://drive.google.com/file/d/1kbNHpB3e33u4uKJHXUu23PisHxQAWj9y/view?usp=sharing) (same as ‘module’ video linked at top of doc)



## Create a linked or full clone

## The script will be able to gather other parameters either interactively (Read-Host) or via your configuration file.

## You should fail gracefully and let the user know if any parameters are in error.