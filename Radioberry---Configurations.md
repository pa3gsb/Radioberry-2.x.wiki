# Radioberry configuration

The Raspberry Pi 5 is the preferred one for new development. This page describes the installation on the Pi 5.

## Requirements

- Raspberry Pi 5 with 64-bit Raspberry Pi OS.
- Linux kernel 6.18.60+rpt-rpi-2712 or newer (check with `uname -r`).

The install script checks this and stops on an older kernel. Update first with:

    sudo apt update && sudo apt full-upgrade && sudo reboot

## Install

I have created a shell script that installs the whole Radioberry software stack for the Pi 5:

- the gateware (CL016 or CL025),
- the kernel driver (RP1-PIO mode) and the device tree overlay,
- the firmware,
- the radioberry service.

See the release information page for the details: https://github.com/pa3gsb/Radioberry-2.x/releases

Open a command window and execute the following commands:

    cd /tmp
    wget https://raw.githubusercontent.com/pa3gsb/Radioberry-2.x/master/SBC/rpi-5/releases/dev/radioberry_install.sh
    sudo chmod +x radioberry_install.sh
    ./radioberry_install.sh

After the first installation, reboot the Pi to activate the radioberry device tree overlay; the script tells you when this is needed.

## Check

All components provide version information. The versions on your Pi will differ from the examples.

**Kernel driver**

    sudo modinfo radioberry

Look for `description: Radioberry SDR device driver. (rpi-5)` and the `version` line.

**Device**

    ls -l /dev/radioberry

The device must exist; the driver creates it after loading the gateware into the FPGA.

**Service**

    sudo systemctl status radioberry

The service must be `active (running)`.

**Firmware**

To see the firmware output, stop the service and start the firmware by hand:

    sudo systemctl stop radioberry
    sudo radioberry

The firmware shows its build version and the gateware version, and starts the packet parts:

    ====================================================================
    ====================================================================
                            Radioberry V2.0

            Build version: 5.1.0

            Have fun Johan PA3GSB

            Report requests or bugs to <pa3gsb@gmail.com>.
    ====================================================================
    ====================================================================
    Radioberry gateware version <major>-<minor>.
    Radioberry, Starting packet control part.
    Radioberry, Starting packet tx part.
    Radioberry, Starting packet rx part.

Stop it with Ctrl-C and start the service again:

    sudo systemctl start radioberry

## Board check

Something not working? You can test the board layer by layer with rbtest.
See: https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry-board-diagnostics

## Next

Do you like to run pihpsdr see https://github.com/pa3gsb/Radioberry-2.x/wiki/Radioberry---PIHPSDR for instructions.
