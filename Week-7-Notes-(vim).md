![Vim Cheat Sheet](https://github.com/James0831/ITC-136/blob/master/useraccount/vimCheatSheet.JPG)

* going over log commands
* sudo su to root then cd /var
* in var we cd /log and then ls -l to look around
* var log auth.log
* last will show the last logins
* look for everthing sudo in auth.log   //grep sudo auth.log
Command mode:<br>
start powerful commands with a colon<br>

Go to line number: :[linenumber]<br>

Line:<br>
Go to end of line: $<br>
Go to the start of line: 0<br>

File:<br>
Go to bottom of file: :$<br>
Go to top of file: gg<br>

Delete a line: dd<br>
Undo: u<br>

Working on multiple files:<br>
Split the screen with two working files: :split [filename] ~/.bashrc<br>
Switch from on screen to another: Ctrl+w Ctrl+w<br>

Close the file: :hide   you will be prompted to save change before you exit<br>

To search: /[search term]<br>

Modes:<br>
Insert mode: i (you can type freely)<br>
To escape insert mode: Esc<br>

Writing and exiting:<br>
:wq  will write and quit (if there is an error it will stop)<br>
:wq! will write and quit (even if there is an error)<br>
:w writes the file without quiting<br>
:q! will force to quit with out writing<br>

[VIM cheat sheet](https://www.fprintf.net/vimCheatSheet.html)