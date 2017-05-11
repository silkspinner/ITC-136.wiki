# Remote access to a Linux system via SSH

![](https://github.com/silkspinner/ITC-136/blob/master/images/asr33.png)

If you are not lucky enough to have a truly awesome remote access device like the classic [ASR-33](https://en.wikipedia.org/wiki/Teletype_Model_33) teletype _pictured above_, you will have to settle for a software substitute known as a **terminal emulator**. The SSH (Secure Shell) protocol provides a secure, encrypted method of communicating with a remote system using a terminal emulator client.

* ### The first step in making an SSH connection is to make sure you have established a valid user account on the remote system.

See this page [[Adding Users in Ubuntu]]

## Launch SSH Client

* ### Once you have established an account on the remote machine, launch your SSH terminal emulator software.

### Windows SSH Client

If you are operating on a Windows OS, a popular and free SSH client is PuTTY.  It is not installed on Windows by default, but it is free and can downloaded here - [PuTTY Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Once installed, launch the PuTTY executable and you will be presented with the initial configuration screen.

![](https://github.com/silkspinner/ITC-136/blob/master/images/PuTTY.PNG)

Enter the IP address of the system you want to connect to, make sure that the SSH protocol is checked, and click the open button to launch your session. If your network is able to establish a connection to the machine specified, you will be presented with a login prompt.

Enter the user credentials for your account on the remote system and you should end up at a Bash prompt in your home directory.

### Linux SSH Client

If your remote system is running on Linux, there is already an SSH client installed by default named appropriately "ssh". To launch an SSH session, open a terminal and enter the following command.

`#ssh (username)@(Remote IP Address)`

for example

`#ssh myuser@172.31.83.179`

You will be presented with a login prompt, enter the credentials for your account on the remote system. You should end up at a Bash prompt in your home directory.

___

## Group 4 Project - creating user accounts and connecting via SSH

Our group was successful in establishing the required SSH connections. The connection information that I used is presented below along with screenshots of those sessions.

User info1 - Hoang IP=172.31.83.182,  user=**hoang**, pw=**password1**

User info2 - Phil IP=172.31.83.190, user=**user2**, pw=**password2**

User info3 - Daklin IP=172.31.83.133, user=**rikki**, pw=**password2**

![Login1 for Hoang](https://github.com/silkspinner/ITC-136/blob/master/images/login1.PNG)

![Login2 for Chris](https://github.com/silkspinner/ITC-136/blob/master/images/login2.PNG)

![Login2 for Chris](https://github.com/silkspinner/ITC-136/blob/master/images/login3.PNG)


