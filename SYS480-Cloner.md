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
* Connect to Vcenter server

`$server_name = Read-Host -Prompt 'What is the Vcenter server you wish to connect?'`

`$server = Connect-VIServer -Server $server_name`

`Write-Host 'Here is a list of all VMs on this server'`

`Get-VM`
 
* Show folder if there is one

`$folder_name = Read-Host -Prompt 'What folder do you wish to view?'`

`$folder = Get-Folder -Name $folder_name`

`Get-VM -Location $folder_name`
 
* Selecting a basevm

`$basevm_name = Read-Host -Prompt 'what is the name of the vm you want to clone?'`

`$basevm = Get-VM -Name $basevm_name`

`Write-Host 'you picked' $basevm_name`
 
* Selecting the VMhost

`Write-Host 'list of avalable VMHosts'`

`VMHosts = Get-VMHost`

`foreach ($VMHost in $VMHosts){write-host $VMHost.name}`

`$vmhost_name = Read-Host -Prompt 'what is the host you wish to use?'`

`$svmhost = Get-VMhost -Name $vmhost_name`

`Write-Host 'you picked' $vmhost_name`

* Selecting the correct datastore

`Write-Host 'list of available datastores'`

`$datastores = Get-Datastore`

`foreach ($datastore in $datastores){write-host $datastore.name}`

`$dstore_name = Read-Host -Prompt 'what is the datastore you wish to use?'`

`$dstore = Get-Datastore -Name $dstore_name`

`Write-Host 'you picked' $dstore_name`
 
* Selecting a save location

`$save_location = Read-Host -Prompt 'where do you want to save this clone'`

`Write-Host 'this clone will be saved to' $save_location`
 
* Choosing a cloning type, creating a name will be done after a clone type has been chosen
* all shared variables between the two types will be selected before making a clone type choice

`$clone_type = Read-Host -Prompt 'do you want this to be a [L]inked-clone or a clone of the [C]urrent state of the VM?'`

* Linked clone option will ask for a base screenshot before continuing on.

`   if ($clone_type -eq 'L'){`

`       Write-Host 'list of avalable snapshots for the VM you chose'`

`       $snapshots = Get-Snapshot -VM $basevm_name`

`       foreach ($snapshot in $snapshots){write-host $snapshot.name}`

`       $snapshot_name = Read-Host -Prompt 'what is the snapshot you wish to select?'`

`       $ssnapshot = Get-Snapshot -VM $basevm_name -name $snapshot_name`

`       Write-Host 'you picked' $snapshot_name`
 
`       $clone_name = Read-Host -Prompt 'what do you want to call this linked clone? [please add (-linked) to the end of your name]'`
 
`       $newvm = New-VM -Name $clone_name -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $svmhost -Datastore $dstore -Location $save_location}`

* Current state of Vm clone will use the variables asked before, it doesn't need a screenshot 

`   elseif ($clone_type -eq 'C' ){`

`       $clone_name = Read-Host -Prompt 'what do you want to call this clone?'`

`       $newvm = New-VM -Name $basevm -VMHost $svmhost -Datastore $dstore -Location $save_location}`

* else statement to make sure one of the options is used.

`   else {Write-Host 'that is not a valid option'}`
 
