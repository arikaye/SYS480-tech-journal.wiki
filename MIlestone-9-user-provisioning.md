## milestone 9 user provisioning
### creating new groups
* create new groups on the domain controller using the files and command
* [create-groups.yml]()
* [groups.ps1.j2]()
###### ansible playbook -i ansible_production_8.txt -u Administrator@blue12.local -ask-pass create-groups.yml

### creating a new domain administrator
* create a new domain administrator on the domain controller using the files and command
* [new-domain-user.yml]()
###### ansible playbook -i ansible_production_8.txt -u Administrator@blue12.local -ask-pass new-domain-user.yml

### parsing the list of users
* install pwgen
###### sudo apt-get install pwgen

 