Install vim Text Editor
`apt-get install vim`

Install openssh-server software
`apt-get install openssh-server`

Change to the ssh config directory /etc/ssh
`cd /etc/ssh`

Investigate contents
`ls -ltra`

Edit the ssh daemon configuration file using the newly installed vim editor
'vim sshd_config '

  diff sshd_config sshd_config.orig

To restart ssh after configuration changes
`systemctl restart sshd`

To check status of ssh service
`systemctl status sshd`

Add a new user for SSH

`sudo su`

user:public-user
pw:public
