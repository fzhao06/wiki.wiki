#### Create disk: 
`dd if=/dev/zero of=<new image file path> bs=1M count=4096`  size 4 gb \
`dd if=/dev/zero of=<new image file path> bs=1M seek=4096 count=0`  for testing (faster to make, less reliable)

`qemu-img create -f qcow2 <dest file path> 10G -o preallocation=full`
#### Attach Disk:
##### Create an xml file:
\<disk type='file' device='disk'>\
   &nbsp;&nbsp;&nbsp;&nbsp;    \<driver name='qemu' type='raw' cache='none'/>\
&nbsp;&nbsp;&nbsp;&nbsp;   \<source file='<image file path>'/>\
&nbsp;&nbsp;&nbsp;&nbsp;   \<target dev='vdb'/>\
\</disk>\
`virsh attach-device --config vmname <path to xml file>`

`virsh attach-disk --domain vmname <image file path> --target vdb --persistent --config --live`
#### Partition Disk:
`fdisk /dev/vdb`\
Type n, p, enter (partition number), enter enter, t, <some number>, w
#### Format Disk:
`mke2fs -j /dev/vdb1`\
or maybe \
`mkfs.ext4 /dev/vdb1`
#### Remove disk:
`virsh detach-disk vmname <image file path> --persistent --config --live`