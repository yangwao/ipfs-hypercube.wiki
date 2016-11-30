unpack box
download image for Odroid C2 
    http://odroid.com/dokuwiki/doku.php?id=en:c2_release_linux_ubuntu (or here
    http://de.eu.odroid.in/ubuntu_16.04lts/)

pick wisely if you want with UI or without UI (minimal)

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
    
if resource is busy, try unmount it w/ `diskutil unmountdisk /dev/disk2` and repeat dd command

    [i] ~
    ⫸ sync

    ⫸  ssh root@10.162.12.106
    root@10.162.12.106's password:
    Welcome to Ubuntu 16.04.1 LTS (GNU/Linux 3.14.65-73 aarch64)

     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/advantage
    Last login: Wed Nov 30 12:21:21 2016
    root@odroid64:~# sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade

    root@odroid64:~# cat /proc/cpuinfo |tail -n 2
    Hardware	: ODROID-C2
    Revision	: 020c

