# Radioberry running piHPSDR in CW-Mode

## piHPSDR local CW mode

Connect your keyer to the CN301 radioberry IO connector, the latest gateware (72.2) does now support this local cw option.
 
Important is to build the piHPSDR program, by selecting the following options in the Makefile:
* localcw
* gpio

Start piHPSDR and execute the following setup:

[[images/cw-pihpsdr-config.JPG]]

For details about keyer connection : https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry-In-Output.



