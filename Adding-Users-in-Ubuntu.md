## How to add and manage users in Ubuntu

the command visudo allows edit of the etc/sudoers file

etc/sudoers controls which users can have root level access

`sudo su

visudo`

Under User privilege section assign user privileges

***EXAMPLE:*** `user1 ALL=(root, bin, silkspinner: admin, wheel) /bin/kill, /bin/systemctl`

The file /etc/passwd contains all the users on the system

(user):(optional encrypted password):(User ID):(Group ID):(comments):(home dir):(login shell)

***More info*** `#man 5 passwd` (general "man" search technique)

***More info*** `#apropos passwd` (another general "man" search technique)

The file /etc/shadow (hidden) contains password info and optionally aging information

(user):(encrypted password):(date of last pw change):(minimum pw age):(maximum pw age):(pw warning period):(pw inactivity period):(acct exp date):(reserved field)

User1 - pw=passuser1

The command `su - user1` will change to the user1 credentials

The command `sudo -l` will list the privileges for current user 

To reset password

1) become root

2) command is `password`

Group Project creating user accounts and connecting via SSH

Phil

Hoang

Daklon - 172.31.83.133 rikki password2

