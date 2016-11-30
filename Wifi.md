this might be useful https://github.com/hardkernel/linux/tree/odroidc2-3.14.y

    git clone https://github.com/gnab/rtl8812au.git
    cd rtl8812au/
    make
    sudo make install
    sudo modprobe 8812au
    
you may miss kernel source, so it will be best to install linux-headers for your `uname -a`
apt-get install linux-headers-c2
