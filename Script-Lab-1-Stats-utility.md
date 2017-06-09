# Scripting Lab 1

This lab will involve the creation of a "stats" script file which will gather and display some important metrics regarding the system.  Once the stats script is working properly it should be have an associated .desktop file created so stats can be launched from an icon.  Lastly we will add a .png icon file that will provide the image used for our launcher icon.

### 1. Create stats script

location: /usr/local/bin

Edit file in vim

`#vim /usr/local/bin/stats` 

Once complete, set __stats__ be executable

`chmod +x /usr/local/bin/stats`

Contents for stats script shown below with copious comments

```#!/bin/bash
#!/bin/bash
# script to gather and report important system statistics
#

clear

# To populate $diskused, use the df command to show information about usage of disk resources
#    grep the results for "dev/sda1" which is the main hard disk drive
#    use awk to pull the 5th column which is the percentage disk space used
diskused=$( df -h | grep "/dev/sda1" | awk '{print $5}' )

# To populate $memfree, use the free command to show human readable variant of memory usage
#    grep the results for "Mem:" which represents the main system memory
#    use awk to pull the 7th column which is the memory available in Giga Bytes
memfree=$( free -mh | grep Mem: | awk '{print $7}' )

# To populate $users, use the who command to everyone that is currently logged in.
users=$( who )

# To populate $connections, use the netstat command to show network connections
#    grep the results for "tcp" to filter for just Internet connections
connections=$( netstat | grep tcp )

echo -en "\e[1;107;90m *** Important System Stats Snapshot ***\e[0m\n
          \e[1;49;32m     Disk Used: $diskused\e[0m\n
          \e[1;49;36m     Free Memory: $memfree\e[0m\n\n
\e[1;107;90m Logged in Users\e[0m\n
\e[1;49;35m$users\e[0m\n\n
\e[1;107;90m Open Internet Connections\e[0m\n 
\e[1;49;93m$connections\e[0m\n
"
```
### Output from stats script looks like this

![](https://github.com/silkspinner/ITC-136/blob/master/images/stats.PNG)


### 2. Create stats.desktop launcher file

* location /usr/share/applications

Edit file in vim

`#vim /usr/share/applications/stats.desktop` 

Once complete, set __stats.desktop__ to be executable

`chmod +x /usr/share/applications/stats.desktop`

Contents for stats.desktop file shown below

```[Desktop Entry]
Version=0.1
Name=Stats
Comment=generated program
Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"
Icon=/usr/share/icons/tux-nemo.png
Terminal=false
Type=Application
Categories=Utility;Application;
```

### 3. Download and icon image for launcher

In this case I have chosen an icon image named __tux-nemo.png__ to represent my stats launcher.

![Stats launcher Icon](https://github.com/silkspinner/ITC-136/blob/master/images/tux-nemo.png)

Download and install this file at the location specified in the stats.desktop configuration, /usr/share/icons

At this point the stats script can be launched by executing the stats.desktop launcher file.

### 4. Add icon to desktop (optional)

If you want a stats launcher on your desktop, copy the stat.desktop to your desktop.

`cp /usr/share/applications/stats.desktop ~/Desktop`

Now an image of your launcher icon should appear on the Desktop,  double-click to launch stats script.

