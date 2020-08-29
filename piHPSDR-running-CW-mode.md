# Radioberry running piHPSDR in CW-Mode


<Need to update this page>

P-1 does not support the transfer of the sidetone, speed and other pihpsdr cw setup parameters. Meaning that the CW is implemented in piHPSDR. 


Compiling or building piHPSDR, using the make command you need to uncheck the option in the Makefile:
localcw
gpio

## piHPSDR setup

[[images/cw-menu.JPG]]





