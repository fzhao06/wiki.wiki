#### Files Manip.
`ln -s <source> <dest>` creates soft link\
`tar -xzvf <source>` untars tar.gz file
#### Processes
`ps aux | grep <search term>` lists processes with search term in description
#### Memory
`free -m` lists RAM usage (last column is available free RAM)\
`fdisk -l` lists disks on machine
#### Virtual Machines
`virt-clone --original <source vm> --name <new vm name> --auto-clone` copies shutdown vm
