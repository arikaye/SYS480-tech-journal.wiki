## Milestone 8 BLUEX.LOCAL
### Milestone 8.1 Deploying a DC
**creating a GUIless windows server**
* create a GUIless windows server with the WIN-server iso
* add local admin "deployer"
###### net user /add deployer key=password
###### net localgroup Administrators deployer /add
* sysconfig timezone, manual downloads, and install all updates
###### sysconfig
* add sshd
* sysprep the system, check the generalize box and set it to shutdown
###### cd \Windows\System32\Sysprep
###### sysprep
* create a screenshot and call it base

**dc-blue12**
* create a linked clone with the base snapshot of the GUIless windows server with cloner and set it to the BLUE-LAN. leave it turned off.
* get the mac address of the Blue-lan interface, in PowerShell
###### Get-NetworkAdaptor fw-blue12

**issueing out ansible code**
[Ansible_provisions_8.txt]
[vyos_static_mapping.yml]
* useing the code files above enter the command to issue it to the blue firewall enter in the ip you wish to staticlly map and the MAC address of the port used
###### ansible-playbook -i Ansible-provisions_8.txt --ask-pass -u vyos vyos-static-mapping.yml