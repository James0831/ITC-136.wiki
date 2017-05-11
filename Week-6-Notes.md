to add a user//  adduser tom -c "he's really cool"
<br>
adduser uses useradd
<br>
useradd you have to specifi where the new user is going
<br>
from root# vim /etc/adduser.conf   so you can change the defaults
<br>
On a network you have LDAP -> Linux, Mac uses LDAP directly too,  Active Directory -> windows
<br>
LDAP stands for Lightweight Directory Access Protocol
<br>
Used to run a new system accounts. They often have no login  /bin/nologin
<br>
User accounts start at 1000 and UID are form 100-500. This is to prevent any overlap 
<br>
Groups are good to give out permissions
<br>
Two philosophies for creating groups, Project and User.
<br>
Project is used to put people in groups by the things they're working on. Users, Staff
<br>
On a User system every user gets their own group depending on who they want to work on their files. When a user is created, so is a group by the same group name.
</br>
<br>to login to a machine from the terminal use// ssh [username]@IPaddress

* how to install is config
* how to add users
* how to ssh to another machine via PuTTy and the commandline





<br>
