## Creating and configuring a AWS instance through a command terminal
### preping
* install python3
###### sudo apt install python3-pip
* now install awscli
###### sudo pip install boto boto3 awscli
* you can use the command below to check to see if it installed correctly.
###### aws --version
* create a folder for key pairs on the desktop
* generate keys and send it to the folder you created.
###### ssh-keygen -t rsa

### setup
**Get AWS user credentials**
* log in to your AWS account and go to the classroom. From there click on the account details to get the user identifier keys.
* create a .aws/folder and a credentials text file 
###### ls -la ~/.aws/credentials
copy and paste the keys from the account details to the credentials text file
* run aws configure
###### aws configure
* press enter to conferm the keys
* enter us-east-1 for region
* enter json for output format
* test to see if everything worked out
###### aws sts get-caller-identity

**Importing keys**
* with the ssh keys generated import the public key to AWS 
###### aws ec2 import-key-pair --key-name ari-sys480 -public-key-material fileb://~/Desktop/AWS-sys480/sys480.pub --dry-run
###### aws ec2 import-key-pair --key-name ari-sys480 -public-key-material fileb://~/Desktop/AWS-sys480/sys480.pub

**Add a security group**
* add a security group to AWS
###### aws ec2 create-security-group --group-name ari-480-sec --description "made for AWS" --dry-run
###### aws ec2 create-security-group --group-name ari-480-sec --description "made for AWS"
* when run correctly it will display the group id, copy and save it somewhere for the next parts

**Add inbound rules**
* create ssh and https inbound rules for the security group.
* for https
###### aws ce2 authorize-security-group-ingress --group-id sg-#### --protocol tcp --port 443 --cidr 0.0.0.0/0
* for ssh
###### aws ce2 authorize-security-group-ingress --group-id sg-#### --protocol tcp --port 22 --cidr 0.0.0.0/0

### Deploying the instance
* first steps is to get the vpcid
###### aws ec2 describe-vpcs
* now find and copy the vpcid somewhere(vpc-c84983b5)
* do the same for subnets
###### aws ec2 describe-subnets
* find the Subnetid (subnet f5f73ac4) and the Vpcld (vpc-c84983b5) make sure the 2 Vpcids match. save these somewhere too
* go to the AWScli click launch instance and find the instance ami of the one you want (ami-0885b1f6bd170450c) and save it as well
* get the security group id you used earlier 
* once you have all of that copy the format and run it

![image](https://user-images.githubusercontent.com/47860515/99294041-7f495700-2811-11eb-80d9-b94748346517.png)

* go to the awscli and check to see if the instance is running.
* once running get the public dns name of the instance
* now ssh into the instance
###### ssh -i /Desktop/AWS-sys480/sys480-pri ubuntu@ec2-54-89-50-144.compute-1.amazonaws.com

### Ansible
**pinging with ansible**
* using the ansible-aws.txt code. ping the ubuntu instance
[amazon-aws.txt](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/ansible-aws.txt)
###### ansible aws -m ping -i ansible-aws.txt
**installing nginx**
* on the AWSCLI open up a inbound rule for port 80
* run the code with the nginx.yml file
[nginx.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/nigex.yml)
###### ansible-playbook -i ansible-aws.txt nigex.yml
* open up a web browser to see if nginx installed successfully. you should see a nginx install message. 