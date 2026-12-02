# Raspberry PI (RPI) Setup.

The Raspberry Pi must be running Raspberry Pi OS, based on Debian.

The Raspberry Pi 5 is the preferred one for new development! 


## Getting the software.

Download 

* the formatter for SD Cards from SDCARD.org and format a SD card.

* the Raspberry Pi Imager available from: https://www.raspberrypi.org/downloads/

Use the Imager to install the Operating System.

## First Start and Setup 
Connect to a network and boot the RPI.

After installing the following configuration must take place:
[[images/rpi-config-select.jpg]]
### RPI Config :   check SSH, VNC, I2C and uncheck SPI!
[[images/rpi-config.JPG]]

### FTP Server
Iam using the FTP server to transfer files between PC an RPI using FileZilla.

sudo  apt-get install vsftpd

change the parameter into write-enable=YES  of the following config file: /etc/vsftpd.conf 

sudo service vsftpd restart 



