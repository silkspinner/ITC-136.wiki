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


