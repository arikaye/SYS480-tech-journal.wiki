### Super ubuntu
**wiping the box**
* log into the supermicr server
* mount the ubuntu-20.10 live server iso from the 480share to the box and reboot it
* open up a virtual keyboard and open up the boot menu (F11)
* select ubuntu and preform a standard set up with openssh and deployer as a the username
* once all is done give the box an static IP with netplan

![image](https://user-images.githubusercontent.com/47860515/100801301-cc265380-33f5-11eb-8f1e-30564bea44d7.png)
* then run "sudo Netplan apply" and "Ip addr" to apply and check if the ip address was set correctly

* ssh from another machine to the box with the username and IP used during set up
###### ssh deployer@192.168.3.22

**installing docker**
* to install the latest version of docker follow the commands listed
###### sudo apt-get install \apt-transport-https \ca-certificates \curl \gnupg-agent \software-properties-common 

* get the docker key
###### curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

* adding a repository
###### lsb_release -cs
###### sudo add-apt-repository \"deb [arch=amd64] https://download.docker.com/linux/ubuntu \focal \stable"

* check and see if docker installed correctly, run hello world
###### sudo docker run hello world

**makeing a new user**
* on the super box creat a new named user with password and add them to the sudo, adm, and docker groups
###### adduser ari
###### usermod -aG sudo ari
###### usermod -aG adm ari
###### usermod -aG docker ari

* from another machine ssh as the new user and run the following command to see if user was added to the groups correctly
###### id (or id ari)

**install docker-compose**
###### sudo curl -L "https://github.com/docker/compose/release/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

* chmod the file
###### sudo chmod +x /usr/local/bin/docker-compose

* execute the file
###### docker-compose -v

**sshfs**
* Install sshfs on the Xubuntu VM
###### sudo apt-get install sshfs

* Make a file for the super box to mount to in the home directory
###### mkdir super12-mount

* On the super box clone your git hub repository and add a docker folder to it.

* On the Xubuntu VM, run an echo command that saves a file to the mount folder
###### echo sshfs-test > super12-mount/sshfs-test

* if you check the home directory there should be a new mount folder and the file in it.

* you can edit these files through studio code (use file -> open folder), any edits made to the file when saved will be applied to the file on the super box


