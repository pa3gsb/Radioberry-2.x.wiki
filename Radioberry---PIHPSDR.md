# PIHPSDR 

## Building PIHPSDR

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


git clone https://github.com/g0orx/pihpsdr

cd pihpsdr

Removing the comment indicator '#' before the option RADIOBERRY. 

If you want to use the CW option remove the # indicator before LOCALCW_INCLUDE=LOCALCW and GPIO_INCLUDE=GPIO

## Setup

[[images/gpio-setup.JPG]]

## Running

First load the firmware and start then sudo ./pihpsdr

And you are in business!