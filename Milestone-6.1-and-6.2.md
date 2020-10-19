## 6.1: Blue Network and vyos Provisioning with Ansible
**Code for creating a virtual switch and port group**

[Code for cloner](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/Cloner.ps1)

[Code for switch and port group](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/Switch.ps1)

[Cloner json](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/Cloner.json)


## 6.2 Ansible and fw-blueX

[Utility functions code (changing network interfaces and getting IPs from VMs)](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/utility.ps1)

**ansible codes**
* make sure the vyos fw (fw-blue12) is on the 480-WAN network

[ansible](https://github.com/arikaye/SYS480-tech-journal/tree/master/480/ansible)

* to issue a play book the files used need to have the correct file paths in order to used other necessary files

* with the files here, use command: 
###### ansible-playbook -i ansible_provisions_6.2.txt -u vyos --ask-pass vyos-config.yml

* the vyos-config.yml file is linked to the config.sh.j2 file which executes the setup of the firewall. 

* the dhcp code is much like the the one used to add the firewall rules, the codes are in the ansible folder. 

