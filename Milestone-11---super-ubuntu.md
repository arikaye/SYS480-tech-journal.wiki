### Super ubuntu
**wiping the box**
* log into the supermicr server
* mount the ubuntu-20.10 live server iso from the 480share to the box and reboot it
* open up a virtual keyboard and open up the boot menu (F11)
* select ubuntu and preform a standard set up with openssh and deployer as a the username
* once all is done give the box an static IP with netplan

![image](https://user-images.githubusercontent.com/47860515/100801301-cc265380-33f5-11eb-8f1e-30564bea44d7.png)
* then run "sudo Netplan apply" and "Ip addr" to apply and check if the ip address was set correctly  