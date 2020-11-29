# Radioberry configuration

The radioberry running on a RPI4 

I have created a shell script for installing the radioberry software.

See the release information page https://github.com/pa3gsb/Radioberry-2.x/releases

See release information how to get the install script on to your raspberry pi.

## Install
In a terminal window you can run the install script:
./radioberry_install.sh

You are getting the following response:

Installation of radioberry setup
You need to install [CL016/CL025/driver/firmware/systemd/reboot] ?


You choose an option by typing: CL016 to execute CL016, do not use Yes or Y; retype the given option.
If the execution is done you need to start the install script again to select the next option.

The options can be execute again; so if the firmware is updated you can run the firmware option again; no need to remove installed software.

Bij opening the install shell script with your favorite editor it is possible to see what is done, but hereby also some explanation:

## Options
About the options [CL016/CL025/driver/firmware/systemd/reboot] 


### option CL016:  
gets the gateware (for the cyclone cl016)  from HL2 git repo and install the rbf file into the folder /lib/firmware

### option CL025:  
gets the gateware (for the cyclone cl025)  from HL2 git repo and install the rbf file into the folder /lib/firmware  

Depending on your hw choose CL016 or Cl025

This option does copy the gateware; radioberry.rbf to the /lib/firmware folder. 


### option driver:

For the radioberry a driver is developed. 
In this step the driver is compiled and installed. 

At the end of this process the script is doing a modinfo radioberry command which shows the driver information.

Checking if the driver is installed please use the command:

sudo lsmod |grep radioberry ; this command must result 

an other option is to look in the folder /dev there the radioberry must be present.

The driver is loading the radioberry.rbf gateware into the FPGA.


### option firmware:

Installs the firmware using the installed driver.
The script is downloading the repo and will build and install the firmware.

if you are installing for the first time you can now start the radioberry just typing radioberry.

if you are doing a re-install because of an update you need first to close the started firmware by running

sudo systemctl stop radioberry and than execute the radioberry firmware software.

In the logging the loaded gateware versions is presented; this should be no 0 or 255; if that is the case
the gateware is not uploaded into the FPGA; please check the kern.log in the /var/log folder; search for Error: 


### option systemd:

setups the control of the radioberry as a sort of service.

sudo systemctl enable radioberry

sudo systemctl disable radioberry

sudo systemctl start radioberry

sudo systemctl stop radioberry

sudo systemctl restart radioberry

sudo systemctl status radioberry 

Enables you to unload / load the radioberry firmware.

After a reboot the system will start the radioberry service and will make the firmware available.


### option reboot:

after installation reboot the rpi and your radioberry can be used running an external SDR program.



So all the options must be followed in the sequence mentioned; when installing for the first time.

Having setup the radioberry software you are able by running a SDR program on a seperate computer.


## Check

===========================================================================
**_$ sudo modinfo radioberry_**
filename:       /lib/modules/5.4.51-v7l+/kernel/drivers/sdr/radioberry.ko
**version:        0.7**
license:        GPL
description:    Radioberry SDR device driver. (rpi-4)
author:         Johan Maas - pa3gsb@gmail.com
srcversion:     753F1653130B45CCCC5FE2A
alias:          of:N*T*Csdr,radioberryC*
alias:          of:N*T*Csdr,radioberry
depends:        
name:           radioberry
vermagic:       5.4.51-v7l+ SMP mod_unload modversions ARMv7 p2v8 

===========================================================================
**_$ sudo systemctl stop radioberry_**

===========================================================================

**_pi@raspberrypi:~ $ sudo radioberry_**

====================================================================
====================================================================
			Radioberry V2.0  RPI-4 version


	Supports 4 receivers and 1 transmitter.

	**Build version: rpi-4-2020-11-29**

	Have fune Johan PA3GSB


	Report bugs to <pa3gsb@gmail.com>.
====================================================================
====================================================================
**Radioberry gateware version 72-3.**
Radioberry firmware initialisation succesfully executed.
No alex or generic filters interface board connected to radioberry
Radioberry, Starting packet rx part. 
Radioberry, Starting packet control part. 
Radioberry, Starting packet tx part. 

===========================================================================


## Next
Do you like to run pihpsdr see https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry---PIHPSDR for instructions.

	


