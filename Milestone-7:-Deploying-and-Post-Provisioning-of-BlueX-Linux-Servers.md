## Milestone 7:Deploying and Post Provisioning of BlueX Linux Servers
* Create 3 centOS linked clones (centos-1,2,3), and add them to the Blue12 network using the  cloner and utility program.
* do the same for 2 Xubuntu linked clones.

* on the 480 firewall set up a static route to connect to the Blue-Lan network
###### set protocols static route 10.0.5.0/24 next-hop 10.0.17.200

* SSH into the BLue-LAN firewall and display all the DHCP lease that have been sent sent out and match them with the IP of the linked clones. To get the IP of the linked clones use the getIP function in [Utility.ps1](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/utility.ps1)  

* to get the DHCP leases from the Blue-firewall
###### show DHCP server leases

* using ansible to ping all the centos VMs, same with ubuntu
###### ansible centos_server -m ping -i (ansible_provisions) -u deployer --ask-pass
- [ansible_provisions_7.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_provisions_7.txt)
- [ansible_provisions_7.2.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_provisions_7.2.txt)

* to remember a keypair in the current session
###### eval $(ssh-agent)
###### ssh-add

* to push out a public key, same for ubuntu
###### ansible-playbook -i ./ansible_provisions -u deployer -K --ask-pass push-key.yml
- [push-key.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/push_key.yml)

* to edit the configureation of both centos and ubuntu vms
###### ansible-playbook -i ansible_provisions_#_networking XXXX-networking.yml
- [ansible_provisions_7_networking.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_provisions_7_networking.txt)
- [ansible_provisions_7.2_networking.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible_provisions_7.2_networking.txt)
- [centos-networking.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/centos-networking.yml) 
- [ubuntu-networking.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ubuntu-networking.yml)
- [ifcfg-script.j2](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/centos/ifcfg-script.j2)
- [ubuntu-script-j2](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/ubuntu/netplan-script.j2)

* make sure the correct file path to the correct script is in the networking yml