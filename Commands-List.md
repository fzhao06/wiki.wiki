#### Files Manip.
`find <search directory> -name "<search term>` finds file \
`ln -s <source> <dest>` creates soft link\
`tar -xzvf <source>` untars tar.gz file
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
