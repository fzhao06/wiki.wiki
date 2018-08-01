#### Create disk: 
`qemu-img create -f qcow2 <dest file path> 10G -o preallocation=full`
#### Attach Disk:
`virsh attach-disk --domain vmname <image file path> --target vdb --persistent --config --live`
#### Partition Disk:
`fdisk /dev/vdb`\
Type n, p, enter (partition number), enter enter, p, w
#### Format Disk:
`mkfs.ext4 /dev/vdb1`\
or maybe \
`mke2fs -j /dev/vdb1`
#### Remove disk:
`virsh detach-disk --domain vmname <image file path> --persistent --config --live`