## How to add and manage users in Ubuntu

the command visudo allows edit of the etc/sudoers file

etc/sudoers controls which users can have root level access

`sudo su

visudo`

Under User privilege section assign user privileges

**EXAMPLE:** `user1 ALL=(root, bin, silkspinner: admin, wheel) /bin/kill, /bin/systemctl`