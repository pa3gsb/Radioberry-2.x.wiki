# Raspberry PI (RPI) Setup.

The raspberry pi must be running the raspbian operating system, based on Debian.

I the near future i will make an image!!! Stay tuned.

## Getting the software.

Download 

* the formatter for SD Cards from SDCARD.org and format a SD card.

* the OS from https://www.raspberrypi.org/downloads/noobs/ the zip file.

Extract
Unzip the downloaded file and copy all the files to the formatted SD card.

## First Start and Setup 
Connect to a network and boot the RPI.

After installing the following configuration must take place:

### RPI Config :   check SSH, VNC, SPI and I2C

### FTP Server
Iam using the FTP server to transfer files between PC an RPI using FileZilla.
sudo  apt-get install vsftpd

change the parameter into write-enable=YES  of the following config file: /etc/vsftpd.conf 

sudo service vsftpd restart 

### pigpio
Library for controlling the IO of the RPI.
sudo apt-get install pigpio

### wiring PI
Another library for controlling the IO of the RPI.
sudo apt-get install git-core

git clone git://git.drogon.net/wiringPi
make

i2c
sudo apt-get install libi2c-dev

