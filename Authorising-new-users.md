In order to authorise a new user to write to the `dbloader`, follow these steps:

1. Add the user as a member to the e-group `cms-mtd-db`
2. Add its username in `/etc/passwd` as
```
useradd -c '[real_name]' -d /afs/cern.ch/user/[home_dir] -g 1399 -u [uid] -s /bin/bash [username]
```