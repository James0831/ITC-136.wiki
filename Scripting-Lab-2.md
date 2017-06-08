When you're done, write a wiki page describing how to use the script that links to the script in your github.  Submit the link to your wiki.

    #!/bin/bash

    location=$( pwd )
    username=$USER
    userid=$( id -u $username )
    privileges=$( sudo -l | grep '(' )
    ``processes=$( ps -aux | grep $username | grep /usr/bin )

    echo "You are currently at: $location"
    echo -e  "\nYour user name is: $username"
    echo -e  "\nYour UID is: $userid"
    echo -e "\nYour privileges are: $privileges"
    echo -e "\nProcesses currently running:"
    echo "$processes"

In the top part of the script is where we defined each of the variable that we used.
* location - to get our location we used pwd (print working directory) and this writes the full pathname of the current working directory
* username - to get our username we used $USER