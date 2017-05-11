## 

1. To see who has logged in to a Linux system use the __last__ command

2. To see who is currently logged in to a Linux system use the __who__ command.

3. To temporarily disable a user, edit the /etc/passwd file and change (user)/bin/bash to (user)/bin/nologin

4. To force a logout of the user first use __who -u__ to determine their PID, then use __sudo kill PID__

5. On a Debian derived version of Linux, including Ubuntu, the easiest way to remove a user and their home directory is the command __deluser (username)__. For standard Linux systems use the command __sudo userdel (username)__ to remove the user, and __sudo rm -r /home/username__.

6. Use the command __who -u__ to determine the UID of the user, then use __pkill -u UID__ to kill the processes belonging to that user.

7. To have a file added to a new user's home directory, (as root) add the file to the /etc/skel folder.

8. Edit the .profile file in that users home directory, add any commands to the bottom of that file.

The folder /etc/profile.d applies scripts to all users
The file ~/.profile is execute every time that user is loaded
The file /etc/skel/.profile is the script "template" used for new users


