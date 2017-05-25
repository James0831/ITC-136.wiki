* echo $SHELL // show bin/bash
* to create a variable  // imavar = "look everybody I'm a variable"
* echo $imavar // this will output the string created above
* df -h //shows how much space you have on your file system  df=disk free
* -h // human readable
* du -h // disk used relative where you are
* if you want to write this to a file you >> to the "filename"
* example:  du -h / >> mynewfile
* df - h | grep "/dev/sda1" | awk '{print$5}'
* grep will grab the "/dev/sda1" row and awk will grab the 5th column
* env // shows the defaults  | to less to read line by line
* the bin in path is binary
* sudo vim /usr/local/bin/itc136  then i to insert script
* then wrote 
* echo "This is the itc136 ln /usr/local/bin/itc136" to the file
* chmod +x //change mode  and this is +x add execute
* Wrote to the /usr/local/games/  file
* free -m // show the free memory -h will make it easier to read
* [varname]=$(free -mh | grep Mem: | awk '{print$7}') //created a variable name memfree to show the available memory
* sudo vim /usr/local/bin/stats
* created a script in stats







-------------------------------------------------------------------------------------------------------------
<br>
### History From Week 8
<br> 65  echo $SHELL
<br>   66  imavar="look everybody I'm a variable"
<br>   67  echo imavar
<br>   68  echo $imavar
<br>   69  df -h
<br>   70  man df
<br>   71  man dfman df\
<br>   72  man df
<br>   73  du -h
<br>   74  df -h | grep "/dev/sdal" | awk '{print$5}'
<br>   75  df -h | grep "/dev/sda1" | awk '{print$5}'
<br>   76  df -h
<br>   77  diskused=$(df -h | grep "/dev/sda1" | awk '{print$5}')
<br>   78  echo $diskused
<br>   79  export diskused
<br>   80  export myvar="diskused"
<br>   81  env | less
<br>   82  vim /usr/local/bin/itc136
<br>  83  sudo vim /usr/local/bin/itc136
<br>  84  ls -l /usr/local/bin/itc136
<br>   85  itc136
<br>   86  chmod +x
<br>   87  sudo chmod +x /usr/local/bin/itc136
<br>   88  itc136
<br>   89  sudo vim /usr/local/bin/itc136
<br>   90  itc136
<br>   91  echo #PATH
<br>   92  echo $PATH
<br>   93  sudo vim /usr/local/games/itc136
<br>   94  sudo chmod +x /usr/local/games/itc136
<br>   95  ls -l /usr/local/games/itc136
<br>   96  itc136
<br>   97  echo $PATH
<br>   98  PATH="/usr/local/sbin:/usr/local/games:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/bin:/snap/bin"
<br>   99  echo $PATH
<br>  100  itc136
<br>  101  sudo vim /usr/local/games/itc136
<br>  102  itc136
<br>  103  echo $diskused
<br>  104  df -h
<br>  105  free -m
<br>  106  df
<br>  107  free -m -h
<br>  108  free -mh | grem Mem:
<br>  109  free -mh | grep Mem:
<br>  110  free -mh | grep Mem: | awk '{print$7}'
<br> 111  memfree=$(free -mh | grep Mem: | awk '{print$7}')
<br> 112  echo $memfree
<br>  113  netstat | grep tcp
<br>  114  netstat | less
<br>  115  netstat | grep tcp
<br>  116  netstat | less
<br>  117  netstat | grep tcp
<br>  118  netstat | less
<br>  119  netstat | grep tcp
<br>  120  connections=$(netstat | grep tcp)
<br>  121  echo $connections
<br>  122  netstat | grep tcp
<br>  123  who
<br>  124  users=$(who)
<br>  125  echo $users
<br>  126  sudo vim /usr/local/bin/stats
<br>  127  sudo shmod +x /usr/local/bin/stats
<br>  128  sudo chmod +x /usr/local/bin/stats
<br>  129  stats
<br>  130  sudo vim /usr/local/bin/stats
<br>  131  sudo chmod +x /usr/local/bin/stats
<br>  132  stats













