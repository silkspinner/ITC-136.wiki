

## stats script

location: /usr/local/bin

---

```#!/bin/bash
# script to gather and report important system statistics
#

clear

# use the df command to show information about usage of disk resources
# grep the results for 
diskused=$( df -h | grep "/dev/sda1" | awk '{print $5}' )

memfree=$( free -mh | grep Mem: | awk '{print $7}' )

connections=$( netstat | grep tcp )

users=$( who )

echo -en "\e[1;107;90m *** Important System Stats Snapshot ***\e[0m\n
          \e[1;49;32m     Disk Used: $diskused\e[0m\n
          \e[1;49;36m     Free Memory: $memfree\e[0m\n\n
\e[1;107;90m Logged in Users\e[0m\n
\e[1;49;35m$users\e[0m\n\n
\e[1;107;90m Open Internet Connections\e[0m\n 
\e[1;49;93m$connections\e[0m\n
"```

===

## stats.desktop

* location /usr/share/applications

===

```[Desktop Entry]
Version=0.1
Name=Stats
Comment=generated program
Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"
Icon=/home/silkspinner/Desktop/tux-nemo.png
Terminal=false
Type=Application
Categories=Utility;Application;```

## tux-nemo.png

location: /usr/share/icons or /home/silkspinner/Desktop

