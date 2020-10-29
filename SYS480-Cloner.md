## Milestone 5 Cloner
**adding VCenter to the Domain**
* go to menu and select administration
* then go to single-sign on configuration and turn the number of days for password change to 0
* go to Active directory domain and click on join domain and enter the appropriate information
* once done, a reboot is needed go to https://vcenter-ari.ari.local:5480/login and login in with administrator@vcenter.local credentials
* once done check AD and see if vSphere is in the default computers tab
* go back to vcenter administrator single sign on configuration and go to identity sources and add one for AD and list the domain
* set the new identity source as the default
**adding users**
* go to single sign on users and groups and find the administrator group
* search for the Domain Admins tag and add it to the group.
* log out and log back in with domain admin credentials (ari-adm)

### Cloner PowerShell script

[cloner code](https://github.com/arikaye/SYS480-tech-journal/blob/master/480/480-code/Cloner.ps1)