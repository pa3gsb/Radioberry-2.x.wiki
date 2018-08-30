Radioberry running piHPSDR in CW-Mode

-------------------------------------

Radioberry is supporting: 
protocol-1 (p-1)
protocol-2 (p-2) is under development.
by using a hermeslite program.


For CW the implementation for p-1 and p-2 is different.

P-1 does not support the transfer of the sidetone, speed and other pihpsdr cw setup parameters. Meaning that the CW is implemented in piHPSDR. For p-2 the cw settings are available; these settings will be transfered to the FPGA and the FPGA is implementing the CW mode.

Compiling or building piHPSDR, using the make command you need to uncheck the option in the Makefile:
localcw
gpio

piHPSDR setup
+++++++++++++

<screen gpio >

<screen cw setup>


protocol-1 
++++++++++

Credits for Christoph DL1YCF! He did almost all the work to get the CW running at the RPI.

Some implementation details:
- cw engine (producing iq and sidetone and softtone)
- CAT support
- keyer connected via fpga, linked to rpi 

where to find keyer connection keyer see link:

https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry-In-Output


protocol-2
++++++++++

As mentioned before, p-2 does transfer sidetone, speed and other pihpsdr cw setup parameters. 
Enabling the implementation of CW in the FPGA using the settings in CW setup menu of the pihpsdr.

Some implementation details:
- cw sample generate in FPGA.
- keyer connected to fpga, linked to rpi 
- request for ptt change via protocol-2 to piHPSDR
- pihpsdr sends ptt and will make the sidetone.
- timing in FPGA hard coded:
ptt-delay (0-255 ms) set to 20ms
hang time(releasing ptt) (0 - 1000ms )  set to 300ms
- hermeslite informs execute CW @fpga 