## Milestones bare metal lab
* pay attention to the rules and configurations in the Vyos.

## Milestone AD
* use the custom installation rather than the upgrade. since I didn't have a widows OP installed yet i could not upgrade.

* having trouble with ssh it will not take the password though I know it is correct. Could be something wrong with permitions. RDP also doesn't work, the problem between the SSH and RDP issues could be the same.

* terns out the issues are different. When using RDP with the Administrator user name there was a successful connection.

* even after working with Devin, still could not figure out why SSH will not work. Devin thinks it might be something in the program itself. will see what happens once we try again to fix it 

* turns out the issue is that I missed the collen in the item properties command for ssh.
## Milestone Vcenter
* when logging into vcenter my credentials were denied. Don't think I entered anything wrong during the initial setup. Hopefully this is fixable.

* Needed to delete the Vcenter VM entirely and recreate it. fortunately this time I managed to get in to vcenter and complete the deliverable. I think I miss typed something during the initial configuration(specifically the SSO tap).regardless of what the error was, I got it to work.

## Milestone Fog 4.1 -4.5
* Milestone 4.1 was completed without issue
* Milestone 4.2 was completed without issue
* Milestone 4.3 was completed without issue
* Milestone 4.4 there was one small issue regarding using ssh to get into fog from xubuntu. it is not able to get into it with a user name but able to with root.
* Milestone 4.5 after the fog-capture-target when thtough the instalation process that was suppose to link it to fog. however fog is not displaying any hosts when some should be listed.
* turns out the error was cause by not being on the 480-WAN.
* another error popped up with the capture. whenever the capture target vm boots up it runs into a error and the capture fails then it will restart and get a capture error again in an endless loop.
* it is unknown what caused the error to pop up. however when I remade both the image and capture vm, everything worked out.

## Cloner lab
* The initial Vcenter configuration for domain user log on went well. I can now log into vsphere with just "ari" and not administrator@vsphere.local.
* the cloner code is going well. I have every piece there, but I do want to figure out how to select an option instead of needing to type what I want as variables. However something feels off, going to ask Devin if he can take a look.
* Devin saw the code and we use a 'foreach' loop for variables to avoid getting all the information of a variable.

## Milestone 6.1 & 6.2
* (6.1) The code went ok, was a little confused at first with how it should be formatted but with some advice from Devin it all worked out.
* (6.2) the code for the two functions went ok (set network adaptor & get IP address). there were some formatting issues that were a bit annoying to fix.
* (6.2) the ansible part of the lab is giving me a few issues as in I have no idea what to do. I got the filing all set now all I need to do is to do what is needed. however I do not have access to some of the videos in the lab. going to ask Devin for help on the ansible and access to the videos.
* (6.2) when making the config.sh.j2 file, I miss typed Eth0 and put Etho instead. now I can't seem to fix it. the ip says 10.0.5.2 but when I try to ssh into it it comes up as unavailable.
* managed to fix it, I first had to re enable eth0 to use a dhcp address since the script deleted it when it ran. and since I didn't notice the typeo untill after i starting testing my dhcp commands I had to start over from the begining with a snapshot with the typo before I started testing dhcp, add dhcp to eth0, reboot and run the playbook again but this time without the error.

## Milestone 7.1 & 7.2
* ran into an issue with the firewall apparently there was no static route for the firewall to to pass "signals" to the Blue-LAN firewall. Took a bit, but Devin managed to help me out and figure out what was wrong with my static route. 
* Something is wrong with the ansible code specifically it is not setting the IP address yet all the tasks were completed without issue. 
* turns out Xubuntu is not recognizing the file uploaded as a network configuration file
* ended up starting over and creating ubuntu server VMs to finish the lab. Took me till 7:00pm to finish but it worked out in the end.

## Milestone 9
* the first two parts went ok a few errors here and there but I fixed them
* the pw.sh file I made is not working. keep getting permission denied when I try to run it. 
* terns out all I needed to do was run chmod -x to get the file working.

## Milestone 10
* Aside from Freenom not working the lab was finished without issue. Though I will need some clarification from Devin regarding deliverables 6 & 7 as they seem to be the same. 

## Milestone 11
* the sever is not able to see the ubuntu file even though it has been mounted.
* we were unable to figure out why the file was not being mounted but we started over and it worked. the rest of the lab went ok exept a small concern I had with the xubuntu VM.

## Milestone 12
* everything went smoothly, aside from me miss-spelling bind-mounts as bind-mounds everything went ok.