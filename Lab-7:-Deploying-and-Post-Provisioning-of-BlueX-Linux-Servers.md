## Milestone 7:Deploying and Post Provisioning of BlueX Linux Servers
* Create 3 centOS linked clones (centos-1,2,3), and add them to the Blue12 network using the  cloner and utility program.
* do the same for 2 Xubuntu linked clones.

* on the 480 firewall set up a static route to connect to the Blue-Lan network
###### set protocols static route 10.0.5.0/24 next-hop 10.0.17.200

* SSH into the BLue-LAN firewall and display all the DHCP lease that have been sent sent out and match them with the IP of the linked clones. To get the IP of the linked clones use the getIP function in [Utility.ps1](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/utility.ps1)  

* to get the DHCP leases from the Blue-firewall
###### show DHCP server leases



