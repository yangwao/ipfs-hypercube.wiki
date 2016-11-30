    git clone https://github.com/hardkernel/wiringPi.git
    cd wiringPi
    ./build
    sudo chmod a+s /usr/local/bin/gpio

    gpio readall
    gpio mode 0 output
    gpio write 0 1
    gpio write 0 0