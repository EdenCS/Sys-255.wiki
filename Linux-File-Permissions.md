<html><body>
<!--StartFragment--><html><head></head><body><h1>Linux Permissions Quick Reference</h1>
<h2>Commands</h2>
<h3> Create user </h3>
useradd -m -s /bin/bash username

<h3> Create group </h3>
groupadd groupname

### Add user to group
usermod -a -G groupname username

### Change permissions
chmod 640 filename
chmod 750 directoryname

### Change owner and group
chown user:group filename
chgrp groupname filename

### View permissions
ls -l filename
ls -ld directoryname

### Check groups
groups username
</code></pre>
<h2>Permission Numbers</h2>

Number | Means
-- | --
7 | read + write + execute
6 | read + write
5 | read + execute
4 | read only
0 | no access

