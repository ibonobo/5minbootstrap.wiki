Welcome to the 5minbootstrap wiki!

2 issues to work on:


1. this was written for ubuntu server, must update for a debian minimal install in line 45,46 for Debian it should be // "o=Debian,a=stable"; // "o=Debian,a=stable-updates"; // "o=Debian,a=proposed-updates"; "origin=Debian,archive=stable,label=Debian-Security";


2. running it on Debian minimum install requires first  
apt-get update && apt-get install git ansible nano sshpass
then gets the following error

GATHERING FACTS ***************************************************************
fatal: [19#.##.##.##] => Using a SSH password instead of a key is not possible because Host Key checking is enabled and sshpass does not support this.  Please add this host's fingerprint to your known_hosts file to manage this host.

TASK: [Update APT package cache] **********************************************
FATAL: no hosts matched or all hosts have already failed -- aborting


PLAY RECAP ********************************************************************
           to retry, use: --limit @/root/bootstrap.retry

19*.##.##.##               : ok=0    changed=0    unreachable=1    failed=0
