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













