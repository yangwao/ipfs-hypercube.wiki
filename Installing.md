unpack box
download image for Odroid C2 here http://de.eu.odroid.in/ubuntu_16.04lts/

    [i] ~
    ⫸  unxz ubuntu64-16.04lts-mate-odroid-c2-20161017.img.xz
    [i] ~
    ⫸  ls -la ubuntu64-16.04lts-mate-odroid-c2-20161017.img
    -rw-r--r--  1 wao  staff  5745147904 Nov 30 12:18 ubuntu64-16.04lts-mate-odroid-c2-20161017.img
    I'm on mac, so look through diskutil list
    [i] /Volumes
    ⫸  diskutil list
    /dev/disk2 (internal, physical):
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:     FDisk_partition_scheme                        *31.3 GB    disk2
       1:             Windows_FAT_32 NO NAME                 31.3 GB    disk2s1
    [i] ~
    ⫸  sudo dd if=ubuntu64-16.04lts-mate-odroid-c2-20161017.img of=/dev/disk2 bs=1m
    dd: /dev/disk2: Resource busy
    if resource is busy, try unmount it.
    
    [i] ~
    ⫸ sync
