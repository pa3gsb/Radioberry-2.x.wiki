# Radioberry configurations

In principal there are 2 types of configurations for the Radioberry available:

		-) Standalone
		-) Emulator 

The configuration of your choice will do influence the use of the GPIO J8 expansion port of the RPI 
and the radioberry IO.
Pay attention when switching from configuration; that the right IO connections are made.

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


	


