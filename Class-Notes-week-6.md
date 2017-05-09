

DNS uses machinename
Domain Name Service

"phonebook" of machinename with IPaddress

All things users

adduser is only on Debian derived Linux versions, a Perl script that wraps the standard system useradd command
adduser does lots of extra stuff like setting up home directory
q

useradd is available on all Linux versions,
-m adds home directory
-d will allow you to set alternate home directory

You can configure adduser in /etc/adduser.conf file

System account are used for system services

UID and GID under 100 are reserved for predefined services

100 -500 for other system accounts

>500 for users

LDAP used to administer users and groups for a network of systems


