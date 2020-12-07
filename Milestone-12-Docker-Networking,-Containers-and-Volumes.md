## Milestone 12

### Default and Custom Bridge Networking
* From within super12 run ip addr and find the docker interface
* Once confirmed, use the following command to get the IP address 
###### docker network inspect bridge

**Create docker containers (3)**
###### docker container run --interactive --tty --detach --name nginx1 nginx:alpine
###### docker container run --interactive --tty --detach --name nginx2 nginx:alpine
###### docker container run --interactive --tty --detach --name nginx3 nginx:alpine

* Run the following command to make sure they were created successfully
###### docker container ls
###### docker ps

* To get container data (get IPs of each container)
###### docker container inspect nginx1
###### docker container inspect nginx2 
###### docker container inspect nginx3 

* to get into a container
###### docker container exec -it nginx# ash

**Creating a bridge**
* Create a 480-bridge and move the containers to it
###### docker network create --driver bridge 480-bridge
* you can inspect the 480-bridge with
###### docker network inspect 480-bridge

* create a new container in the 480-bridge network
###### docker container run -it -d --name nginx4 --network 480-bridge nginx:alpine

* disconnect the other nginx containers (nginx1,2,3) and add them to the 480 bridge
###### docker network disconnect bridge nginx#
###### docker network connect 480-bridge nginx#

* connect to nginx4 and from there ping the other 3 nginx containers by hostname

###### docker container exec -it nginx# ash
###### ping nginx1
###### ping nginx2
###### ping nginx3

 
### Networking and Exposed Ports
* Remove the 4 docker containers
###### docker container rm -f nginx1 nginx2 nginx3 nginx4

* Create a new container that is exsposed to port 80
###### docker container run -it -d --name nginx-exposed --publish 80:80 --network 480-bridge nginx:alpin
* open a web browser and got to http://super12 and you should see a nginx start page

* The container is run my the docker proxy which can be seen by:
###### sudo netstat -tupan | grep :::80

* Delete this container
###### docker container rm -f nginx-exposed 

* Now create a new container that is ran by the instance itself
###### docker container run -it -d --name nginx-exposed --network host nginx:alpin

* use the netstat command again to see that the host has changed

* browse to the page again

**cleaning up docker**
* remove all containers
###### docker container rm -f XXXXXXX

* now run below as it will pretty much reset docker back to default settings before you created anything
###### docker system prune -a

* you can check if everything was removed with the following commands
###### docker network ls
###### docker image ls
###### docker container ls

### 2 Container Wordpress
* create a new bridge
###### docker network create --driver bridge 480-wordpress

* now create 2 containers with the following commands
###### docker container run --interactive --tty --detach --name mysql --network 480-wordpress --env MYSQL_PASSWORD=***** --env MYSQL_DATABASE=wordpress --env MYSQL_USER=wordpress --env MYSQL_PASSWORD-***** mysql:5.7

###### docker container run --interactive --tty --detach --name wp1 --network 480-wordpress publish 80:80 --env WORDPRESS_DB_HOST=mysql1:3306 --env WORDPRESS_DB_NAME=wordpress --env WORDPRESS_DB_USER=wordpress --env WORDPRESS_DB_PASSWORD=***** wordpress

* open a web browser and navigate to the http://super12 to see if the wordpress settup pops up.

* once all of that is done, remove the containers and run system prune command again
###### docker container rm -f XXXXXXX
###### docker system prune -a

### Docker compose and volumes
* In studio code create a docker-compose.yml file like the one below
 

### NGINX with bind-mount