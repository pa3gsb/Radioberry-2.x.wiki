# Radioberry initialisation

Before using the radioberry some software must be loaded. This must be done after every powercycle or reboot.

## Set Radioberry Supporting Clock
	  
	This program sets the (fysical pin 7) GPCLK0 pin to 10 Mhz.
	This supporting clock is used for:
		-) reset handler
		-) iambic (cw keying) 
		-) heartbeat
		-) ad9866 spi controlling
	It is an important clock but the timing is not used for	the ADC and DAC conversions.
	This program must be called (clock must be set first) before loading the firmware.

run : sudo ./rbclock

The code can be found at : https://github.com/pa3gsb/Radioberry-2.x/tree/master/software/rb-clock

## Loading Firmware

The FPGA must be loaded with the firmware. 

The program will load the firmware, this file must be called 'radioberry.rbf' (raw binary file)

(For CL016 FPGA: Get from the output_files folder the file radioberry-10CL016.rbf and rename to radioberry.rbf
 For CL025 FPGA: Get from the output_files folder the file radioberry.rbf )

** I will make a simple setup routine; promised!

run : sudo ./loadFPGA

The code can be found at :  https://github.com/pa3gsb/Radioberry-2.x/tree/master/software/firmwareloader

## GPIO-Monitor

The radio hat does not contain any LEDs for indication purposes. 

A cheaper solution in presented by a monitor program (found at https://github.com/rricharz/pi-gpio-display)

run : ./gpio-monitor

Resulting in following view:
 
![Radioberry-2.x](https://github.com/pa3gsb/RadioBerry-2.x/blob/master//docs/gallery/gpio-monitor.PNG)

This view tells the following after loading the firmware:

The fysical pin 32 shows the presence of the 10 MHz clock, blinking per second.
The fysical pin 16 shows the presence of the DAC/ADC clock, in receive mode blinking per second, 
in transmit mode blinking twice a second.