Tuesday April, 18th

General discussion of Copyright & licensing
* Creative Commons
* GPL (human readable form)
* Google images licensing filter

Group project to choose license
* We chose MIT license

Main difference between Freeware and Open Source is distributability

Video - Tesla releasing their patents

What other topics will we cover in class -
* From windows to linux RDT
* SAMBA
* CLIPS printing
* File shares
* Kerberous <->
* Linux security model
* User accounts
* Gimp
* OpenOffice and friends
* Eclipse
* Authentication/ system logs - grep/filtering
* Linux version of Active Directory, GNOME or LDAP

### Thursday 4/20

Command line work today, booting KDE

******```|```****** - pipes commands together

******```| more```****** - paginates long output

******```| less```****** - paginates long output better than more, arrow & page keys for navigating, "/" to search then "n" for next

******Kill (PID)****** - Kills a process by PID (Firefox PIDs, 3053, 3169)

******top****** - shows resource consumption in total and by process

******last****** - shows last logins

******lsof****** - Lists open files, "-i :80" to list processes listening to port 80

******whereis (processname)****** - shows the file locations for the processes related files, starting with the execuatble
 
******```pstree```****** - tree view of process

******```ps```****** - viewing processes

******```ps aux```****** - view all processes

PS output field definitions

* ******PID****** = Process ID
* ******%CPU****** = CPU usage % for each process
* ******VSZ****** = 
* ******RSS****** = 
* ******%MEM****** = Memory usage % for each process
* ******TTY****** - Teletype - shows if process is using TTY
* ******STAT****** = 
* ******START****** = Time process started
* ******TIME****** = Processor time consumed
* ******COMMAND****** = Name of the process

LibreOffice
* Writer = Word
* Calc = Excel
* Base = Access
* Impress = Powerpoint


**ls /** - List files in root directory

**ls -l** - List files in current directory with details

file permissions -

```
first char is file type =file, l=link, d=dir

rwx read/write/execute for owner, group, everyone
 
chmod (new permissions) - to change file permissions chmod 777 gives full permissions
