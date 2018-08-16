#### Files Manip.
`find <search directory> -name "<search term>` finds file \
`ln -s <source> <dest>` creates soft link\
`tar -xzvf <source>` untars tar.gz file \
`grep -rnw '/path/to/somewhere/' -e 'pattern'` finds files with pattern \
`egrep -ir --include=*.{php,html,js} "(<pattern>)" <file path>` finds file with pattern
#### Git
`git checkout -b <new branch> <commit hash>` will create new branch to test older revision \
`git checkout <commit hash>` will detach head to older revision \
`git branch -d <branch to delete>` will delete branch, must be in different branch to delete \
`git rebase HEAD~<num> -i` will allow edits of last num commits, like dropping \
#### Machine Settings
`sysctl kernel.hostname=<hostname>` set hostname \
`sysctl net.ipv4.conf.all.forwarding=1` enable vm internet access
#### Processes
`ps aux | grep <search term>` lists processes with search term in description
#### Memory
`free -m` lists RAM usage (last column is available free RAM)\
`fdisk -l` lists disks on machine
#### Packages
`rpm -qi <package name>` info about installed package
#### Virtual Machines
`virt-clone --original <source vm> --name <new vm name> --auto-clone` copies shutdown vm\
`virsh start/reboot/destroy/undefine <vmname>` starts/reboots/stops/delete vm\
`virsh domifaddr <vmname>` get ip address
#### Shortcuts
##### Command line
`Ctrl k` delete to end of line\
`Ctrl u` delete to start of line\
`Ctrl w` delete to start of word \
`Alt d` delete to end of word\
`Alt f` move forward one word\
`Alt b` move backward one word
