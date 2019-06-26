# Radioberry configurations

In principal there are 2 types of configurations for the Radioberry available:

		-) Standalone
		-) Emulator 

The configuration of your choice will do influence the use of the GPIO J8 expansion port of the RPI 
and the radioberry IO.
Pay attention when switching from configuration; that the right IO connections are made.

## Explaining these 2 types of configuration

The radioberry was initially designed to use as a standalone radio. Using the WIFI or Ethernet connection for other data than radio high load of IQ data samples. Keeping the CPU processors load as low as possible, therefore we are using the SPI interface. Further more making as many GPIO ports available as possible to make a standalone radio. Also with the idea that if you are using the ethernet port for supporting the IQ data you could better use a Hermes Lite 2 radio type of radio.<br/>This configuration mode is working in a half duplex setup. Supporting 1 rx and 1 tx option.

<br/><br/>
But of course there were request to make the radioberry supporting protocol 1 and protocol 2 for external SDR programs, meaning sending the IQ sample data over the ethernet module of the attached rpi. The radio operator is using a seperate computer to do the DSP processing, doing the heavy work. This makes it possible to increase the load of the CPU usage for reading the data from the GPIO ports by the emulator program. That is why there are less pins available on the GPIO rpi header.<br/>This configuration mode is working in a full duplex setup.  Supporting 2 rx slices and 1 tx option.


## Seperate Setup per type of configuration
This means that there is seperate gateware and firmware program per radioberry configuration available. 

((( i will make a release including these 2 configuration options ))))

## Standalone

For the radioberry there are two preferable SDR programs available:

		-) pihpsdr by John Melton, G0ORX.
		-) Quisk by Jim Ahlstrom, N2ADR

For the standalone mode, using pihpsdr a release is created.
The release can be found at : https://github.com/pa3gsb/Radioberry-2.x/releases/tag/2018.10.0

Follow the instructions as given for the release!

Running your rpi connected to the internet you can use in a command window the following command to retrieve the archive:

	wget https://github.com/pa3gsb/Radioberry-2.x/releases/download/2018.10.0/release_2018.10.0.tar
	
(Example for getting the standalone 2018.10.0 release)

Pay attention:
To use the radioberry in the standalone mode it is required to do an additonal setup at the RPI.

The release does not contain the wdsp library.

How to build this library see: https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry---PIHPSDR for instructions.

(Learning by doing is one purpose of the project... i think building your own wdsp library gives fun!) 


## Emulator mode

In this mode a connection to a network is required, preferable a wired one.

!!!Pay attention a small hw mod is required!!!

For the emulator mode i still need to make a release.

Detailed technical information can be found at: https://github.com/pa3gsb/Radioberry-2.x/blob/master/fd-firmware/readme.txt

.... need to work things out... hope to find time soon!
code can be found at: https://github.com/pa3gsb/Radioberry-2.x/tree/master/fd-firmware
In the emulator mode there are 2 modes possible:

	-) openhpsdr protocol-1 
	-) openhpsdr network protocol (a.k.a. protocol-2)

For both modes there is only 1 FPGA firmware available (of course one for each Cyclone (CL016 and CL025) variant.)

Use the loadFPGA software and run the c-part of the firmware sudo ./radioberry


	


