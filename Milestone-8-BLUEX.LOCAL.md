## Milestone 8 BLUEX.LOCAL
### Milestone 8.1 Deploying a DC
**creating a GUIless windows server**
* create a GUIless windows server with the WIN-server iso
* through powershell add a delployer user to the admins group
###### $Password = Read-Host -AsSecureString
###### New-LocalUser "name" -Password $Password -FullName "name" -Description "CompleteVisibility"
###### Add-LocalGroupMember -Group Administrators -Member name   
* sysconfig timezone, manual downloads, and install all updates
###### sysconfig
* add the sshd service and ssh to use powershell
###### Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
###### start-service sshd
###### Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\Shellids -name ConsolePrompting -value $true
###### New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -Properytype String  -Force
* sysprep the system, check the generalize box and set it to shutdown
###### cd \Windows\System32\Sysprep
###### sysprep
* create a screenshot and call it base

**dc-blue12**
* create a linked clone with the base snapshot of the GUIless windows server with cloner and set it to the BLUE-LAN. leave it turned off.
* get the mac address of the DC-Blue interface, in PowerShell
###### Get-NetworkAdaptor dc-blue12

**issueing out ansible code**
- [Ansible_provisions_8.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/Ansible_provisions_8.txt)
- [vyos_static_mapping.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/vyos-static-mapping.yml)
- [Ansible_production_8.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_production_8.txt)
- [Windows-networking.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/windows-networking.yml)
- [Windows-domain.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/windows-domain.yml)
* useing the code files above enter the command to issue it to the blue firewall enter in the ip you wish to staticlly map and the MAC address of the port used
###### ansible-playbook -i Ansible-provisions_8.txt --ask-pass -u vyos vyos-static-mapping.yml

If everything worked you can ping the domain_controller with the ansible script
###### ansible domain_controller -m win_ping -i ansible_production_8.txt --ask-pass

* on the domain controller set up the time-zone, domain, and deploy directory
###### ansible-playbook -i Ansible-production_8.txt --ask-pass Windows-networking.yml

* create a new forest in the domain
###### ansible-playbook -i Ansible-production_8.txt --ask-pass Windows-domain.yml 

### Milestone 8.2
- [Create-OU-2.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/Create-OU-2.yml)
* create Organizational Units in the domain controller
###### ansible-playbook -i Ansible-production_8.txt --ask-pass Create-OU-2.yml

* to check to see if they have been made SSH into the domain controller as deployer
###### Get-ADObject -Filter { ObjectCLass -eq 'organizational unit' }  

### Milestone 8.3
* create a windows server GUI VM called valhalen
* On ansible_provisions_8.txt change the static_map_name to valhalen
###### ansible-playbook -i Ansible-provisions_8.txt --ask-pass -u vyos vyos-static-mapping.yml
* enter the ip you want (10.0.5.6)
* then enter the MAC address for the network adaptor for valhalen

* if it worked check the blue-fw and check the DHCP server to see if the MAC address is mapped.

* [domain-joiner](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/domain-joiner.yml)

* once it has been mapped run the domain joiner code and enter in the right user info to join it to the domain.
###### ansible-playbook -i ansible_production_8.txt --ask-pass -u deployer domain-joiner.yml

### Milestone 8.4
* create 2 windows linked clones (workstation-1 & workstation-2) and add them to the domain and put them in the workstations OU.

###### ansible-playbook -i ansible_production_8.4.txt --ask-pass -u deployer domain-joiner.yml
* [ansible_production-8.4.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_production_8.4.txt)
* [windows_software-2.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/windows-sofware-2.yml)
* run the windows software code and set it to add the inputted programs to both workstations. 
###### ansible-playbook -i ansible_production_8.4.txt --ask-pass -u deployer windows_softare-2.yml

### Milestone 8.5
* enabling high performance power

* [power.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/power.yml)

###### ansible-playbook -i ansible_production_8.4.txt --ask-pass -u deployer power.yml

* enable RDP on the vms and firewall for only domain admins

* [rdp.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/rdp.yml)

###### ansible-playbook -i ansible_production_8.4.txt --ask-pass -u deployer rdp.yml
