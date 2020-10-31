## Milestone 8 BLUEX.LOCAL
### Milestone 8.1 Deploying a DC
**creating a GUIless windows server**
* create a GUIless windows server with the WIN-server iso
* add local admin "deployer"
###### net user /add deployer key=password
###### net localgroup Administrators deployer /add
* sysconfig timezone, manual downloads, and install all updates
###### sysconfig
* sysprep the system, check the generalize box and set it to shutdown
###### cd \Windows\System32\Sysprep
###### sysprep
* create a screenshot and call it base

**dc-blue12**
* create a linked clone with the base snapshot of the GUIless windows server with cloner and set it to the BLUE-LAN. leave it turned off.
* get the mac address of the Blue-lan interface, in PowerShell
###### Get-NetworkAdaptor fw-blue12