# Running an SDR program

The radioberry uses the openHPSDR Protocol-1. You can run the SDR program on the Raspberry Pi itself, or on another computer in the network.

## piHPSDR on the Raspberry Pi

piHPSDR is maintained by Christoph van Wüllen, DL1YCF:

https://github.com/dl1ycf/pihpsdr

There you can read how to compile and install piHPSDR on the Raspberry Pi. The repository has a README and a manual with the instructions; the WDSP library is part of the repository.

For using CW with piHPSDR, see [piHPSDR - CW](https://github.com/pa3gsb/Radioberry-2.x/wiki/piHPSDR-running-CW-mode).

## Thetis on a PC

You can also connect to the radioberry over the network with an SDR program on a PC, for example Thetis on Windows. The radioberry firmware (the radioberry service) must be running on the Raspberry Pi, and the PC must be in the same network.
