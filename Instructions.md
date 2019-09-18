## How to control IC-910H using raspbian os and modified Gpredict

### Settings on the radio should be (pressing SET for 1 second)
    CI - Addr = 60
    CI - bAud = 19200
    CI - trn = on


### Installation Instructions

Enable vnc, wifi, localization, memory split
    sudo raspi-config 

    sudo apt-get update && sudo apt-get -y upgrade
    sudo apt purge wolfram-engine libreoffice* minecraft-pi sonic-pi
    sudo apt clean
    sudo apt autoremove
    sudo reboot now

    sudo apt install libtool intltool autoconf automake libcurl4-openssl-dev

    sudo apt install pkg-config libglib2.0-dev libgtk-3-dev libgoocanvas-2.0-dev haveged

    wget https://github.com/jharwinbarrozo/rigcontrol/archive/master.tar.gz
    ls ./ 
    tar -xvf master.tar.gz
    cd ./rigcontrol-master

change first the root password, then login as root to do the next steps

    sudo passwd root 

    ./autogen.sh
    make
    make install

logout as root

    exit 

### Install Hamlib 3.3

    cd ~/Downloads/
    mkdir hamlib
    cd hamlib
    wget https://github.com/Hamlib/Hamlib/releases/download/3.3/hamlib-3.3.tar.gz
    tar -xvzf hamlib-3.3.tar.gz
    cd hamlib-3.3
    ./configure
    make
    sudo make install
    sudo ldconfig

    sudo reboot now

Create a bash script

    nano /home/pi/autorigctld.sh

put this line script. Important for this to work (**Never put -c 60 or the CI-V address in the rigctld**)

    rigctld -r /dev/ttyUSB0 -s 19200 -m 344 -t 4532 &

then save control-o

    chmod +x autorigctld.sh

Modify LXDE autostart (assuming **you will be using VNC** instead of normal HDMI display)

    sudo nano /etc/xdg/lxsession/LXDE-pi/autostart

put this line at the LXDE-pi autostart file

    @lxpanel --profile LXDE-pi
    @pcmanfm --desktop --profile LXDE-pi
    @xscreensaver -no-splash
    @/home/pi/autorigctld.sh
    @gpredict
    point-rpi

save control-o

If VNC refuse to connect to the computer _**“connection refused”**_ do this:

    sudo apt-get install haveged

this will make mouse movement after boot, that’s the problem when you don’t have mouse and trying to use VNC, server is dead. And the only solution is to have this installed.