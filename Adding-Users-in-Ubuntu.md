
## How to add and manage users in Ubuntu

### Adding a user in Ubuntu

Since Ubuntu is a derivation of the Debian version of Linux you can take advantage of the **adduser** command.  The **adduser** command is a Perl script that wraps the standard Linux **useradd** and provides some helpful assistance in creating users.

Of course to add users you will need to have root privileges. To add a normal user "shakti" in Ubuntu, including a /home/shakti directory, simply use this command:

`#adduser shakti`

The same thing can be accomplished using the standard Linux useradd command like this:

`#useradd -m shakti`

### Setting user privileges

The command `visudo` allows edit of the `/etc/sudoers` file

The **sudoers** file controls, which users can operate with root privileges.

`#sudo su`

`#visudo`

Under User privilege section assign user privileges

***EXAMPLE:*** `user1 ALL=(root, bin, silkspinner: admin, wheel) /bin/kill, /bin/systemctl`

The file **/etc/passwd** contains all the users on the system.

#### /etc/passwd format

**(user):(optional encrypted password):(User ID):(Group ID):(comments):(home dir):(login shell)**

***More info*** `#man 5 passwd` (general "man" search technique)

***More info*** `#apropos passwd` (another general "man" search technique)

The file `/etc/shadow` (hidden) contains encrypted passwords and optionally password aging information.

#### /etc/shadow format

**(user):(encrypted password):(date of last pw change):(minimum pw age):(maximum pw age):(pw warning period):(pw inactivity period):(acct exp date):(reserved field)**

The command `su - user1` will change to the user1 credentials

The command `sudo -l` will list the privileges for current user 

To reset password, become root, then command is `passwd`

## Launch SSH Client

* ### Once you have established an account on the remote machine, launch your SSH terminal emulator software.

