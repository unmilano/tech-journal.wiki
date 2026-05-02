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

480-utils/
    * 480-utils.psm1      
    * 480drivers.psm1         
    * 480config.json 


run these commands
```
    cd modules
    code $profile
	$env:PSModulePath = $env:PSModulePath + ":<!--StartFragment--:/home/user3/milestone 5/NET-SEC-SYS-480/modules"
```


## Create a linked or full clone
The code being referenced is heavily inspired by [Hasan Hashim](https://github.com/hasanhashim1/NET-SEC-SYS-480/blob/main/Milestone%205%20-%20480.psm1%20-%20S24/lab%20solutions.md) This is purely for review purposes.
The following code is intended to purely connect to the primary vm. There are some bells and whistles, like a json file that both the file that coutains the 480Connect variable comes from. 
```
# this code connects to the vm it's supposed to be communicating with.
function 480Connect([string] $server){
    $conn = $global:DefaultVIServer
    #are we already connected
    if ($conn){
        $msg = 'Already Connected to: {0}' -f $conn

        Write-Host -ForegroundColor Green $msg
    }
    else{
        $conn = Connect-VIServer -Server $server
        #if this fails, let Connect-VIServer handle the encryption
    }
}

#480driver - some stuff to interface the user but primarily intended to obtain the 480 configuration via the modules folder
$conf = Get-480Config -config_path ":/home/anthony"
480Connect -server $conf.vcenter_server

Write-Host "Please Select your VM"
Select-VM -folder "BASEVM"

#480json this connects the server to a variable, and gives the vm_folder variable the basevms to work with
{
    "vcenter_server" : "vcenter.anthony.local"
     "vm_folder" : "BASEVM"

}

```

this code converts json objects into powershell objects. ideal for collecting networking information.
```
function Get-480Config([string] $config_path){
    Write-Host "Reading " $config_path
    $conf = $null
    if (Test-Path $config_path){
        $conf = (Get-Content -Raw -Path $config_path | ConvertFrom-Json)
        $msg = "Using configuration at {0}" -f $config_path
        Write-Host -ForegroundColor Green $msg
    }
    else{
        Write-Host -ForegroundColor "Green" "No Configurtion"
    }
    return $conf
}
```
this code allows the user to select any vm from the current machine they are interfaced in.
```
function Select-VM([string] $folder){
    $selected_vm=$null
    try{
        $vms = Get-VM -Location $folder
        $index =1
        foreach($vm in $vms){
            Write-Host [$index] $vm.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        #480-TODO need to deal with an invalid index (consider making this check a function)
        $selected_vm = $vms[$pick_index -1]
        Write-Host "You picked " $selected_vm.name
        #note this is a full on vm object that we can interact with
        return $selected_vm
    }

    catch{
        Write-Host "Invalid Folder: $folder" -ForegroundColor "Red"
    }
}
```
## The script will be able to gather other parameters either interactively (Read-Host) or via your configuration file.

## You should fail gracefully and let the user know if any parameters are in error.