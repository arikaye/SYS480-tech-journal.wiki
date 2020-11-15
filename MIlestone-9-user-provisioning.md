## milestone 9 user provisioning
### creating new groups
* create new groups on the domain controller using the files and command
* [create-groups.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/create-groups.yml)
* [groups.ps1.j2](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/windows/groups.ps1.j2)
###### ansible playbook -i ansible_production_8.txt -u Administrator@blue12.local -ask-pass create-groups.yml

### creating a new domain administrator
* create a new domain administrator on the domain controller using the files and command
**(I know it says user but it is for admins)**
* [new-domain-user.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/new-domain-user.yml)
###### ansible playbook -i ansible_production_8.txt -u Administrator@blue12.local -ask-pass new-domain-user.yml

### parsing the list of users
* install pwgen
###### sudo apt-get install pwgen

* [sh.pw](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/pw.sh)
* [list.csv](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/files/list.csv)
* you may need to run chmod -x sh.pw in order to un the file
###### ./sh.pw ansible/files/list.csv > ~/users-with-pass.csv

* after the entries are given a password
* [csv_parser.yml](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/ansible/csv_parser.yml)
###### ansible playbook -i ansible_production_8.txt -u Administrator@blue12.local -ask-pass csv_parser.yml
* when asked, enter in the file path for the file with the usernames, groups, and passwords. 