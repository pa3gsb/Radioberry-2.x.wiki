### ## This page is only applicable when you are willing to run in standalone mode.

# PIHPSDR 

## Building WDSP

To setup the excellent pihpsdr software, follow the instructions which can be found at: https://github.com/g0orx/pihpsdr/blob/master/release/documentation/pihpsdr-build.pdf 

Short summary is also placed here:

First the WDSP library must be build.

Before that the following dependencies must be installed:

sudo apt-get install libfftw3-dev <br>
sudo apt-get install libgtk-3-dev <br>
sudo apt-get install libasound2-dev <br>
sudo apt-get install libusb-1.0-0-dev <br>
sudo apt-get install wiringPi <br>

If you do not have git already installed then enter the following command:
sudo apt-get install git

You can clone the wdsp repository; git clone https://github.com/g0orx/wdsp

cd wdsp
make

If it compiles OK then run the commands:
sudo make install
sudo ldconfig


## Building PIHPSDR

git clone https://github.com/g0orx/pihpsdr

cd pihpsdr

Open the Makefile file and remove the comment indicator '#' before the option RADIOBERRY. 

If you want to use the RPI IO remove the # indicator before GPIO_INCLUDE=GPIO
If you want to use the CW option remove the # indicator before LOCALCW_INCLUDE=LOCALCW and GPIO_INCLUDE=GPIO

For building the executable, please run :
- make clean
- make 

## Setup
Hereby an overview of the GPIO settings:

[[images/gpio-setup.JPG]]

Pay attention!!
Do not use Enable E2 and E3 option; these options are using pins (hard coded) which are used by the radioberry.

The CW buttons are using the BCM pin numbers, 18 and 19. (wiringPi pins  1 and 24)

For the other configuration setting the wiringPI numbers are used.

Radioberry uses 23, 27, 28, 29, 10, 11, 12, 13, 14, 0. do not use the numbers for gpio extensions.

Detailed information about GPIO - Radioberry connections: [GPIO - Radioberry](https://github.com/pa3gsb/Radioberry-2.x/wiki/GPIO-RPI---Radioberry)


## Running

First load the firmware and start then sudo ./pihpsdr

And you are in business!