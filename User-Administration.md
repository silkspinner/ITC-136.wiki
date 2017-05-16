## 

## :memo: Common User Administration Tasks

### 1. Who has logged in :question:
 
To see a history of who has logged in to a Linux system, locally or remotely, use the __last__ command.

### 2. Who is currently logged in :question:

To see who is currently logged in to a Linux system use the __who__ command.

### 3. How to disable a user :question: 

To temporarily disable a user edit the __/etc/passwd__ file and change __(user)/bin/bash__ to __(user)/bin/nologin__

### 4. How to force logout of a current user :question:

To force a logout of the user first use __who -u__ to determine their PID, then use __sudo kill PID__

### 5. How to remove a user and their home dir :question: 

On a Debian derived version of Linux, including Ubuntu, the easiest way to remove a user and their home directory is the command __deluser (username)__. For standard Linux systems use the command __sudo userdel (username)__ to remove the user, and __sudo rm -r /home/username__.

### 6. How to stop all processes run by a user :question:  

Use the command __who -u__ to determine the UID of the user, then use __pkill -u UID__ to kill the processes belonging to that user.

### 7. How to have a file pre-populate a new users home dir upon creation :question:

To have a file (or files) added to a new user's home directory, (as root) add the file to the /etc/skel folder.

### 8. How to have a particular script run when a certain user logs in :question: 

Edit the .profile file in that users home directory, add the command to run the desired script at the bottom of that file.

The folder /etc/profile.d applies scripts to all users
The file ~/.profile is execute every time that user is loaded
The file /etc/skel/.profile is the script "template" used for new users


