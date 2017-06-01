## Overview
- Check-in
- demo vim cheatsheet
- Conditional, read inputs, and loops
- Lab groups
<br>
<br>
Working with loops<br>

## Comparisons:
<br>-eq	equal to                   <br>
-ne	not equal to               <br>
-lt	less than                  <br>
-le	less than or equal to      <br>
-gt	greater than               <br>
-ge	greater than or equal to   <br>

    #!/bin/sh

    # Prompt for a user name...
    echo "Please enter your age:"
    read AGE

    if [ "$AGE" -lt 20 ] || [ "$AGE" -ge 50 ]; then
	    echo "Sorry, you are out of the age range."
    elif [ "$AGE" -ge 20 ] && [ "$AGE" -lt 30 ]; then
	    echo "You are in your 20s"
    elif [ "$AGE" -ge 30 ] && [ "$AGE" -lt 40 ]; then
	    echo "You are in your 30s"
    elif [ "$AGE" -ge 40 ] && [ "$AGE" -lt 50 ]; then
	    echo "You are in your 40s"
    fi

## For Loops
    #!/bin/sh

    for FILE in $HOME/.bash*
    do
       echo $FILE
    done


    #!/bin/sh
    for user in $( cat /etc/passwd | awk -F ":" '{print $1}'); do
       echo "There is a user called $user"
    done
    
    //the output is "There is a user called [all the usernames]"
      


### output
    /root/.bash_history
    /root/.bash_logout
    /root/.bash_profile
    /root/.bashrc