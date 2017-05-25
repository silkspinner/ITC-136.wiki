### Disk Free

To show file system free space

`df -h`


### Disk Usage

To show file system useage

`du -h`

### Free

To display amount of free and used memory in the system

### command line colors

0. Black

1. Red

2. Green

3. Brown/Yellow

4. Blue

5. Purple

6. Cyan

7. Light grey/white

9. Default
 

`free -mh`

### Variables

Variables store information, in Linux like other environments.

`#myvar='Some text here'`

`#echo $myvar`

`Some text here`

*System variables are uppercased by convention

### Useful system variables

`TERM=xterm`

`USER=silkspinner`

`SHELL=/bin/bash`

`PWD=/home/silkspinner`

`HOME=/home/silkspinner`

`PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin`

`DESKTOP_SESSION=plasma`

---

Set __diskused__ to the percentage of hard-disk space left

`diskused=$( df -h | grep "/dev/sda1" | awk '{print $5}' )`

Set __memfree__ to the amount of free system memory

`memfree=$( free -mh | grep Mem: | awk '{print $7}' )`

Set __connections__ to be list of tcp connections

`connections=$(netstat | grep tcp)`

Set __users__ to be list of everyone logged on

`users=$( who )`

### redirects and pipes

* To send output of commands to a file use __>__

`#(some command) > myfile.txt`

this will overwrite myfile.txt if it exists

* To append the output of commands to a file use __>>__

`#(some command) >> myfile.txt`

* To send the output of commands to other commands use the pipe __|__

`#(some command) | (some other command) | (still another command)`

### Commandline colors

* To support colors add __"-en"__ to echo command

The color change prefix is __"\e[3xm"__ where x is replaced by the color numbers that follow

0. Black

1. Red

2. Green

3. Brown/yellow

4. Blue

5. Purple

6. Cyan

7. Light grey/white

9. Default

Always reset to system colors with this __"\e[0m"__ 

## Thursday 5/25

Open book/notes practical final starting Thursday of week 10

Linux work is either desktop or server, do server

* Certificates

Linux+ Redhat certificates have value

In general certificates are mostly for HR, to get you an interview

Good idea to acquire "a couple" entry level certifications, then make employers pay for others



 




