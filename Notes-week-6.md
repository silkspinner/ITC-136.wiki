## Tuesday 5/9

DNS uses machinename

Domain Name Service

"phonebook" of machinename with IPaddress

### Users

adduser is only on Debian derived Linux versions, a Perl script that wraps the standard system useradd command

adduser does lots of extra stuff like setting up home directory
q

useradd is available on all Linux versions,

-m adds home directory

-d will allow you to set alternate home directory

You can configure adduser in /etc/adduser.conf file

System account are used for system services

UID and GID under 100 are reserved for predefined services

100 - 999 for other system accounts

1000 - 29999 for users

LDAP used to administer users and groups for a network of systems
Lightweight Directory Access Protocol

Active Directory is Windows tool to admin users/groups across a network of systems

IETF  Internet Engineering Task Force oversees LDAP

LDAP RFC - (Request For Comments) defines LDAP standard

### Groups

Groups make it easier to manage permissions

There exist two different group creation and managment philosophies

*Project - Users are grouped by what they are working on, their projects

*User - Users should be able to control their own filespace. Every user gets their own group when created, and can add or subtract users from that group. Ubuntu uses User philosophy for groups.

## Thursday 5/11

file ~/.ssh/known_hosts contains hashed keys from hosts to which you have connected

escalation of permissions or privilege escalation
an example is "sudo su" when you go from user to root

root UID=0






