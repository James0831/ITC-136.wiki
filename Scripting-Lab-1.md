Links to 'stats' script, 'stats.desktop' file, and the .png file/icon for my 'stats.desktop'file
* ['stats'](https://github.com/James0831/ITC-136/blob/master/stats)
* ['stats.desktop'](https://github.com/James0831/ITC-136/blob/master/stats.desktop)
* ['icon'](https://github.com/James0831/ITC-136/blob/master/icon.png)
<br><br>

To create stats we started by using vim

    sudo vim /usr/local/bin/stats 
Once we were done writing the script we had to make it executable

    sudo chmod +x /usr/local/bin/stats
Then I moved stats to stats.desktop so it could be put in the applications folder

    sudo mv stats.desktop /usr/share/application
Then we need to make stats.desktop executable

    sudo chmod +x stats.desktop
Then we put our .jpg image in home/itc-136/Pictures and this does not need to be made executable