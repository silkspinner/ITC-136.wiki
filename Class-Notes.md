## Class notes for ITC136 Spring 2017

***

### Tuesday April, 4

Get at least 10MB thumb drive for portable Ubunto system.

Will be graded on notes, will use GitHub for storing notes and code.

No recordings of classes

Class structure -
Intro session to discuss homework, questions, or areas that are showing up as needing attention.
20 minute-ish lecture
Lab for the rest of class

Putty login - **user= _itc136r_ pw=_itc136_**

![PuTTY Configuration screen](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/PuTTY.PNG)

Linux commands-

* Who - whoami

* Where - pwd

* What - ls, ls -l 

* Navigation - cd

***

### Thursday April 6th

Interpreted vs Compiled languages

Human readable high level computer languages.

Markup languages are one step more toward human readability



Use Github Wiki to create our class notes document


Lab to install Ubuntu VM on school systems

Assignment to complete Wiki document on Creating Hyper-V vm for Ubuntu Linux

***

### Tuesday 4/11

OS is the personality of the computer, provides standardized interaction with all hardware,

Drivers (hardware specific I/O)
System Calls(Libraries)

**OS Kernel**
Allocates CPU time
Allocates memory
Manages processes
Additional resources
Network I/O
Video card interface
Micro Kernel(minimal functionality, farms out tasks) vs. Monolithic Kernel (handles everything)
Kernel modules can add to kernel functionality

**History of Linux**

Unix started with Bell Labs back in pre-breakup days

Bell collaborated with Berkeley and shared early Unix versions with them.

Berkeley rewrote the original Unix when it became copyrighted, which became “BSD” to get around that proprietary restriction. BSD and descendents were distributed for free under Academic licensing models. BSD is most secure.-

Linux - Linus Torvald started as a hobby project, porting UNIX based MINIX to a microcomputer.

GNU - Richard Stalman, and team implemented all of the BSD Unix utilities for Linux at no cost.

Linux plus the GNU tools became what we think of as a Linux distribution.  They distributed Linux under open-source licensing.

Ubuntu (Cononical is the company) decends from Debian and is very “user friendly” version of Linux.  Debian is an old server system, “militantly free tech support”.. Debian is very stable but not cutting edge, Ubuntu has latest features but is not as stable.

Red Hat, used by big corps, aimed at enterprise level usage. NOT Free, licensed.   The free version of Red Hat is CentOS aimed mostly at scientific/academic community.  Fedora is the bleeding edge dev version of Red Hat, also free.

Suse,  mostly used in Europe, but used by medical industry in US.. Desktop & Server versions with much integration testing.  Licensed .  They try to include latest features,  but have robust QA so still are pretty stable. Free version called OpenSuse.

BSD family.  Free BSD released in 1993.  NetBSD, OpenBSD .  The culture of BSD is “Fix it yourself, and submit a bug report and the fix”.  Security-centric!   BSD “Jails” were one of the earliest forms of secure container.  CHRoot is used to isolate a process from the rest of the filesystem.

Linux - Android, 

BSD - OS X, 

Also on Wndows 10, there is a feature that can be installed that adds Bash and GNU Tools to Windows command line.  Sygwintools



**Package Managers**

* Zypper(Suse, OpenSuse)
* apt-get (Debian, Ubuntu)
* yum (Redhat, Fedora, Centos)

Packages use different formats.  Zypper and Yum use RPM packages, Apt-get (.DEB)

Embedded Systems

* Android
* IOs
* Rocu
* Calculators
* Security Systems and Cameras
* Thermostates
* Garage Door openers

***


### Thursday 4/13 

**Desktop installations lab**

For Enlightenment: `Apt-get install e20`

For KDE: `Apt-get install kubuntu-desktop`

History for desktop install session-
1. `apt-get install updates`
1. `sudo add-apt-repository ppa:enlightenment-git/ppa`
1. `apt-get update`
1. `sudo apt-get install e20`
1. `get-apt install update`
1. `get-apt update`
1. `shoami`
1. `whoami`
1. `apt-get update`
1. `apt-get install kde-baseapps`
1. `apt-get install kubuntu-desktop`
1. `sudo dpkg -P unity-scope-gdrive account-plugin-google account-plugin-facebook`
1. `sudo apt-get -f install`
1. `history`

Home work skim chptr 2, read chpt 3 and do review questions

<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

