# **Linux File Permissions** 

_ls -ld [path]_ = will tell you the permissions of a specific file.
> An example is. ls -ld /home/korra

Let's look at Korra's permissions:

drwx- - - - - -
> the first letter "d" refers to what type of file we're looking at. In this case, /home/korra is a directory.

rwx = First three spots of permissions belongs to the owner of the file. korra is the owner of the file. 

> r = read

> w = write

> x = execute
>> *How do you execute a directory? 
>>> Basically what that means is whether the file can travers the directory's content or not.


--- = the second three belong to the group (g). 
> *When a new user is created, a group by the same name is automatically created. Thus korra belongs to the group, korra.
> Currently the three spots aren't filled, but they can be depending on what you choose to let the group have permission to do.

--- = the last three belong to anything that is not specified in the access control list. other (o)

To add a group = _groupadd [name of the new group]_

To add a file to that group = _usermod -aG [name of new group] [file name]_
> Make a new directory where you can apply the permissions to that new group.

_ls -l [path]_ = will show you all permissions of all files in that specific path.

_su - korra_ = will make the user you specify

_chgrp [group name] [directory]_: change the group of a file

***

# **How to change the permissions**

chmod g+w [directory] 
> g = group

> "+" is add

> w = write
>> Basically you're adding writing permission to the group of that specific file. 

* You would do the same for the read and execute permissions. 
* If you want to change the permissions of the owner or other. Where the "g" you would either put "u" for user or "o" for other. 
* You can add multiple permissions at the same time. 
>> ex. chmod u+rwx

id = can be used to see what groups a directory is part of. 

chmod o-r
> The opposite of "+" 
> It takes away a permission instead of adding
> Everything else is the same

chmod o-r * = the asterisk basically means that every file in the specific directory the user is in will have the read permission removed.

chmod 600 filename.txt
> What does the 600 mean?

read     r   100   4
write    w   010   2
execute  x   001   1

user: rwx
group: r
other: 

chmod u+rwz,g+r,o-rwx
in octal: 

chmod 740

