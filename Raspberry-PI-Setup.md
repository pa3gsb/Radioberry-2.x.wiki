# Raspberry PI (RPI) Setup.

The raspberry pi must be running the raspbian operating system, based on Debian.

There was an idea of making an image.
I did make one but before releasing it i found some changes (update of wdsp)....so i quite!

Also following the starting point of the radioberry project; learning and keeping the radioberry in beta fase, i will focus of providing information to do it all by yourself. 

If someone is willing to make an image, feel free to do!

## Getting the software.

Download 

* the formatter for SD Cards from SDCARD.org and format a SD card.

* the OS from https://www.raspberrypi.org/downloads/noobs/ the zip file.

Extract
Unzip the downloaded file and copy all the files to the formatted SD card.

![ddddddd](https://github.com/pa3gsb/Radioberry-2.x/tree/master/docs/wiki/rpi-config-select.JPEG)

The above short instruction can also be found at [Raspberry Pi Setup](https://www.raspberrypi.org/help/noobs-setup/2/)

## First Start and Setup 
Connect to a network and boot the RPI.

After installing the following configuration must take place:


![Select RPI configuration setup](https://github.com/pa3gsb/Radioberry-2.x/tree/master/docs/wiki/rpi-config-select.jpg)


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

sudo apt-get install wiringPi

i2c
sudo apt-get install libi2c-dev

