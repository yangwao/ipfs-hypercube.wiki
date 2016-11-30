this might be useful https://github.com/hardkernel/linux/tree/odroidc2-3.14.y

    git clone https://github.com/gnab/rtl8812au.git
    cd rtl8812au/
    make
    sudo make install
    sudo modprobe 8812au
    
you may miss kernel source, so it will be best to install linux-headers for your `uname -a`
apt-get install linux-headers-c2

wpa_passphrase essid password
cp /etc/network/interfaces.d/eth0 /etc/network/interfaces.d/wlx74da38842c55
edit wlx74da38842c55 file according to your needs, add 
      
    wpa-ssid myssid
    wpa-psk ccb290fd4fe6b22935cbae31449e050edd02ad44627b16ce0151668f5f53c01b

root@odroid64:~/rtl8812AU# ifup wlx74da38842c55
Internet Systems Consortium DHCP Client 4.3.3
Copyright 2004-2015 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/

Listening on LPF/wlx74da38842c55/74:da:38:84:2c:55
Sending on   LPF/wlx74da38842c55/74:da:38:84:2c:55
Sending on   Socket/fallback
DHCPDISCOVER on wlx74da38842c55 to 255.255.255.255 port 67 interval 3 (xid=0x7fe2e647)
DHCPDISCOVER on wlx74da38842c55 to 255.255.255.255 port 67 interval 4 (xid=0x7fe2e647)
DHCPREQUEST of 10.162.12.108 on wlx74da38842c55 to 255.255.255.255 port 67 (xid=0x47e6e27f)
DHCPOFFER of 10.162.12.108 from 10.162.12.1
DHCPACK of 10.162.12.108 from 10.162.12.1
bound to 10.162.12.108 -- renewal in 114847 seconds.


apt-get install network-manager

http://askubuntu.com/questions/461825/connect-to-wifi-from-command-line
http://unix.stackexchange.com/questions/92799/connecting-to-wifi-network-through-command-line