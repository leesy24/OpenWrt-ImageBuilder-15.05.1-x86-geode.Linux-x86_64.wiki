### mount_image.sh
```
$ vi mount_image.sh
#!/bin/sh

boot_start=`fdisk -l $1 | grep ^$1[1] | awk -F" " '{ print $3 }'`
echo Boot start sector = $boot_start

rootfs_start=`fdisk -l $1 | grep ^$1[2] | awk -F" " '{ print $2 }'`
echo Rootfs start sector = $rootfs_start

#fdisk -l $1
sudo mount -o loop,offset=$(($boot_start*512)) $1 mnt/boot/
sudo mount -o loop,offset=$(($rootfs_start*512)) $1 mnt/rootfs/
```

### umount_image.sh
```
$ vi umount_image.sh
#!/bin/sh

sudo umount -f mnt/boot
sudo umount -f mnt/rootfs
```

### placing scripts
* https://askubuntu.com/questions/195652/is-there-a-standard-place-for-placing-custom-linux-scripts
```
$ chmod +x mount_image.sh
$ chmod +x umount_image.sh
$ sudo mv mount_image.sh umount_image.sh /usr/local/bin
```
