# Milestone 4 - Bare Metal Provisioning using FOG

## Fog 4.1 Baseline Centos and First Boot
* Get the CentOS-7 DVD image and put it into the datastore(on ESXi) 
* create a New VM. linux ubuntu, defult settings
![image](https://user-images.githubusercontent.com/47860515/94158200-1caa8f00-fe50-11ea-926d-6f6fee6c3bfc.png)
* set the hard drives to thin provisioning and set the CD ROM to the CentOS 7 DVD image in the datastore.
* power on the VM

**in the CentOS installation**
* set to software infrastructure server
* save to the 16gb disk
* turn on the network
* add a AD user called "deployer"
* set a root password

**once installation is done**
* update the VM
###### sudo yum -y update

* clean up the vm
###### sudo yum clean all

* run command (the system will turn off once command is ran)
###### sys-unconfig

**while the VM is turned off**
* change the CDROM to client device
* Take a snapshot of the VM
* after taking the snap shot change the network to 480-Wan and power on the VM
* See if you have a IP address from DHCP


## Fog 4.2 Powershell, PowerCLI and vCenter Connection
* on Xubuntu terminal, process of using snap to install powershell and other resources
###### sudo snap install powershell --classic
* to install Microsoft visual code
###### sudo snap install code --classic
###### code --install-extension ms-vscode.Powershell
* now once everying is installed use the command to get into powershell from the terminal
###### pwsh

**in powershell**
* install vsphere powerCLI (say yes to all [A])
###### Install-Module VMWare.PowerCLI -Scope CurrentUser
* can confirm of installation
###### Get-Module VMWare.PowerCLI -ListAvaliable

**testing the connection to vcenter**
###### Set-PowerCLIConfiguration -InvalidCertificateAction ignore
###### Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope User
* now connect to vcenter (the user is administrator@vsphere.local) with its password.
###### Connect-VIServer -Server Vcenter-ari.ari.local
* if connected properly, you can check all avaliable VMs
###### Get-VM
 
## Fog 4.3 Creating BASE-VMS with PowerCLI
* In Vsphere create a folder in the VMs and templates tab called BASE-VMs.

* In the terminal on Xubuntu, go into powershell 
* this is for getting specific info on a VM
###### $basevm = Get-VM -Name "Cent0S 7"
###### $basevm

* Do the same to get a snapshot
###### $snapshot = Get-Snapshot -VM $basevm -name "base"
###### $snapshot

* Do the same thing for the vmhost
###### $vmhost = Get-VMHost -name super12.cyber.local
###### $vmhost

* Do the same to get a Datastore
###### $dstore = Get-datastore -Name datastore2-EXSI12
###### $dstore

* Do the same for folders
###### $folder = Get-Folder -Name "BASE-VMS"
###### $folder

**creating a new link clone**
* now that all the variables are made, create a clone using said variables
###### $newvm = New-VM -Name "CentOS 7-base-f20-linked" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder

* After the linked vm is made clone it to a vm and follow the setup setting as usual (thin-provisioning, datastore 2, location in BASE-VMS)

* Do the same process for each base snapshot available
* you will need to edit the $basevm and $snapshot variable for each vm.
* you can delete the linked versions of the VMs.
* after you clone each vm take a base snapshot of each one.

## Fog 4.4 Installing FOG
**inital set up**
* give Fog the ip address 10.0.17.5/24
*set gateway and dns server (10.0.17.2, 10.0.17.4)
* connect it to the domain (make sure DC had A & PTR records for Fog)
* add a sudo user

**using the other datastore**
* elevate to root
###### fdisk -l

* configure disk
###### fdisk /dev/sdb

* create a new partion (press enter for the rest for defaults.)
###### n
###### p
###### press 'w' at the when completed to write

* should have a new partion (sdb#), check with:
###### fdisk -l

* format the sdb# partion
###### mkfs.ext4 /dev/sdb#
 
*edit fstab file
###### nano /etc/fstab

*enter at the bottom of the file: (make sure it is correct)
###### /dev/sdb#        /images ext4      defaults     0 0
![image](https://user-images.githubusercontent.com/47860515/94939920-cf0dd200-04a0-11eb-9fc1-4e1f724dd128.png)

* create the images folder
###### mkdir /images

* mount it
###### mount -a

* can view if it mounted correctly with:
###### mount

**installing fog**
* drop down from root
* install git
###### sudo yum install git
* get fog project from git
###### mkdir foginstall
###### cd foginstall/
###### git clone https://github.com/fogproject/fogproject.git
###### cd fogproject/bin/
###### sudo ./installfog.sh

* follow the installation process to Match the image
![image](https://user-images.githubusercontent.com/47860515/94942954-fff00600-04a4-11eb-9585-3a65c32969b8.png)

* keep moving on with defaults.

![image](https://user-images.githubusercontent.com/47860515/95023744-b5a98900-064c-11eb-8205-934466c7d726.png)

* before moving on ssh through the xubuntu terminal and match the image by adding the services
###### firewall-cmd --add-services XXXXX --permanent
![image](https://user-images.githubusercontent.com/47860515/95023686-65cac200-064c-11eb-9f73-041d922029a9.png)

* now go to the website https://fog/fog/managment and when there click the update button. then go back to the fog vm and press enter.

* once everything has finished installing log into fog and change the password for the default login. default is fog and password


## Fog 4.5 Capture and Deploy
* create a linked clone of xubuntu called (xubuntu-fog-capture-target). use the command from 4.3 to create the link clone.
* once made go to vphere and edit its settings. go to Vm Options -> Boot settings -> check force into bios on next boot on. and change the network to 480-WAN

**In Fog management**
* create a new image in the images tab. match the image.
![image](https://user-images.githubusercontent.com/47860515/95097118-1bece500-06fb-11eb-822b-388258fdf492.png)

* turn on the xubuntu-fog-capture-target vm 

* in the bios go to the boot menu and move the vmware option to the top and save. the when the machine boots act quickly as the fios screen will disappear if not acted upon.

* in AD go to dhcp and turn on scope options 066 & 067

* once scope setting are applyed go the capture target and select quick registration. once the vm displays dhcp initilization messege, turn off the vm and turn back on boot to bios option.

* go to fog and see if there are any hosts listed. 

* on the host listed, in its settings, change the Host image to Xubuntu.

* in the Tasks tab of fog, select the host with the Xubuntu image and create a capture task.

* turn on the capture target but make sure you boot in bios.

**In Vcenter gui**
* once the capture is complete create a new VM called "Xubuntu-fog-deploy"
![image](https://user-images.githubusercontent.com/47860515/95381385-138cd980-08b6-11eb-950e-f609990eb2f8.png)

* before booting it up, turn on boot into bios.

* set the boot to vmware in the bios and preform a deploy image with the selected capture as the image to deploy.