<br>apt-get install vim
<br>apt-get install openssh-server
<br>ls -ltra
<br>vim sshd_config 
<br> ifconfig // a way to get IP address
<br>  cp sshd_config sshd_config.orig
<br>  vim sshd_config
<br>   pwd
<br>   ls -l
<br> adduser (username) // this will add a user name and then ask for the password
<br> visudo  //lets you make edits who has root permissions
<br> add the users under User privilege specification
<br>add the user name followed by what privileges they have
<br>If going to cat passwd | less from user(jcarroll) istead of root
<br>you would use sudo cat /etc/passwd | less
<br> man -k //searches the man pages for the keyword that you enter after  man -k passwd
<br>? apropos passwd
<br>pkexec visudo  //if i break my sudoers file  [here](https://askubuntu.com/questions/73864/how-to-modify-an-invalid-etc-sudoers-file-it-throws-an-error-and-its-not-allo)
<br>
 

<br>  diff sshd_config sshd_config.orig

<br>  ls -ltra