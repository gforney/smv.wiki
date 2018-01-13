 

## Becoming root

* To become root, type:
 su -
* Then type the password.
Note the "-" in "su -" is important. It causes root's startup files to be invoked (i.e., just typing su will not work).

## Adding a user account

If user has an account on the old cluster then use the uid defined in /etc/passwd.BAK on leo.cfr.nist.gov

```
 useradd -u uid user
```

On burn use

 useradd -d /home4/user -u uid user


Set password and synchronize

 passwd user
 pwconv
 passsync

Add information to /etc/passwd about the user you just added.  For example, change

```
 jdoe:x:12345:18660::/home/jdoe:/bin/bash
```

to

```
 jdoe:x:12345:18660:John Doe (NIST):/home/jdoe:/bin/bash
```

See /etc/passwd for other examples.  Then type `passsync` to update your changes.

Add a samba account

```
 smbpasswd -a user
```

## Removing a user account

Edit the /etc/passwd file to remove the user's password entry 

Update the passwd file by typing:

```
 pwconv
 passsync
```

Remove the user's files with:

```
 cd /home
 rm -r user_name
```