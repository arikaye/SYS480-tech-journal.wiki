## Swarm on AWS

**create Security group**

* make sure AWS credentials are up to date.

* use the following command to check
###### aws sts get-caller-identity

* Create a new security group called "480swarm" that only allows your computer to http into the VMs and to allow the instances to talk to each other.

###### aws ec2 create-security-group-ingress --group-name 480Swarm --description "bacon"

* To add the rules 
###### aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 80 --cidr ([your local IP].0/24)

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 22 --cidr 0.0.0.0/0

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 2377 --source-group 480Swarm 

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol udp --port 7946 --source-group 480Swarm 

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 7946 --source-group 480Swarm 

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol udp --port 4789 --source-group 480Swarm 

###### aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 3306 --source-group 480Swarm 

**Create 3 Ubuntu instances**
* a lot of this can be found in the AWS GUI
###### aws ec2 run-instances \ --image-id ami-0885b1f6bd170450c \ --instance-type t2.micro \ --count 3 \ subnet-id subnet-###### \ --key-name (your key pair) \ --security-group-ids (480swarm id #)

* Get the public DNS names and private IP address of each instance created from the AWS GUI.

* Using the public DNS names, Create a ansible file similar to this
* [Swarm-lab.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/swarm-lab.txt)

* Once that is created you can preform a success full ansible ping.
###### ansible swarm -m ping -i swarm-lab.txt

* now create a ansible code to install docker, docker-compose, put the user ubuntu in the docker group. the files should look similar to these
(label each instance with swarm1,2,3)
* [install-docker.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/install-docker.yml)
* [docker.sh](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/docker/docker.sh)
* [compose.sh](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/docker/compose.sh)

* run the script
###### ansible-playbook -i Swarm-lab.txt install-docker.yml

* To see if installed  correctly check docker version and docker-compose version on each instance.

###### ansible all -a "docker version" -i swarm-lab.txt -u ubuntu
###### ansible all -a "docker-compose version" -i swarm-lab.txt -u ubuntu

**Swarm**

* ssh into the instance labeled "swarm1"
###### ssh -i /Desktop/AWS-sys480/sys480-pri ec2-54-87-214-233.compute-1.amazonaws.com

* start the swarm
###### docker swarm init

* make sure to copy the docker swarm join token
* open up two more tabs in the terminal and ssh into the other two instances (swarm2 & swarm 3)
###### ssh -i /Desktop/AWS-sys480/sys480-pri ec2-100-26-121-127.compute-1.amazonaws.com
###### ssh -i /Desktop/AWS-sys480/sys480-pri ec2-100-25-197-181.compute-1.amazonaws.com

* Once there copy paste the docker swarm join token into both of them.

* To see the two joined, on swarm1, check with:
###### docker node ls 

* elevate swarm2 and swarm3 to managers
###### docker node update ip-100-26-121-127 --role manager
###### docker node update ip-100-25-197-181 --role manager

* If you run "docker node ls" again, the instances should have a Reachable manager status label

**starting Wordpress**
* Create a network overlay
###### docker network create --driver Overlay 480-Overlay
###### docker network ls

* Add the WordPress database
###### docker service create --name wordpress_db --network 480-Overlay -e MYSQL_PASSWORD=***** -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD-***** mysql:5.7

* Add the Wordpress service
###### docker service create --name wordpress --network 480-Overlay -e WORDPRESS_DB_HOST=wordpress_db:3306  -e WORDPRESS_DB_USER=wordpress -e WORDPRESS_DB_PASSWORD=***** -e WORDPRESS_DB_NAME=wordpress -p 80:80 wordpress:latest

* To check both services installation:
###### docker service ls

* to get service data
###### docker service ps wordpress
###### docker service ps wordpress_db

* Open Swarm1 in a web browser via its hostname and setup wordpress
* Once setup is complete login and create a post.
* Open two more tabs in the web browser and enter in the hostnames of the other two instances, you should be seeing the post you published.

  