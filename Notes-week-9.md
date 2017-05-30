## Tuesday 5/30

Scripts can be divided in to 2 groups

1. Scripts that require user input

2. Scripts that get input info from the environment

The later are required when the user has information that is not stored in the computer.

## Scripting structures

__"If"__ conditional for  scripting

```
if [test]; then
   (true clause)
elif [test]; then
   (elif clause)
else
   (false clause)
fi
```

__For__ loop

```
For $user in $(cat /etc/password); do
   (for loop clause)
   usermod -L L $user
done
```

## Git commands

`git clone (repo url)` Command to clone a remote Github repository

`git status` show the current file system state versus the git repo branch

`git add *` add all changed files to the git staging area

`git commit -m "commit eomment goes here"` commit change set to local repo

`git push origin master` upload all changes in local git repo to github

`git pull origin master` download all changes from github repo to local repo

---
## Assignment notes for scripting writeup __Create Script and desktop icon__

to make the script executable as a command put in the path, (As Root) put in /usr/local/bin

To make .desktop file show up as an icon in your application menu in Unity, copy it (As Root) to /usr/share/applications



