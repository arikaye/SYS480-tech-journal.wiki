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


## Fog 4.3 Creating BASE-VMS with PowerCLI


## Fog 4.4 Installing FOG


## Fog 4.5 Capture and Deploy