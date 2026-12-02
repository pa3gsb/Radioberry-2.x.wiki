# rbtest: from FAIL to measuring point

rbtest stops at the first layer that fails and prints a `hint:` line with it. This page lists per layer the typical failures, the likely cause and where to measure. Pin numbers are FPGA pins (Cyclone 10 LP, E144) or AD9866 pins (64-lead LFCSP), unless it says "header" (the 40-pin header of the Pi).

> Repairs are at your own cost and risk. Before you heat anything: first a visual check with a magnifier or microscope for solder bridges and pins that do not touch their pad.

## Layer 0: preparation

| Message | Likely cause | Measure / do |
|---|---|---|
| driver is still loaded | rbtest could not stop the driver | `sudo systemctl stop radioberry && sudo modprobe -r radioberry`; otherwise boot without `dtoverlay=radioberry` |
| configuration lines not available | another overlay or program uses BCM13/22/24/26/27 | check `config.txt` for other overlays |
| DATA0 or DCLK stays low with pull-up | short to GND | DATA0 = header 33 → FPGA 13 (also CW-R); DCLK = header 18 → FPGA 12 |

## Layer 1: loading the FPGA

The message names the step that went wrong. In order:

| Step | Likely cause | Measure |
|---|---|---|
| NSTATUS does not follow NCONFIG | NCONFIG or NSTATUS line, or the FPGA has no power | the FPGA supplies (1V2 IC204, 2V5 IC201, 3V3 IC203); NCONFIG (header 13 → FPGA 14), NSTATUS (header 37 → FPGA 9, pull-up R302) |
| CONF_DONE not low at start | CONF_DONE stuck high or open (the pull-up R301 pulls an open line high) | CONF_DONE (header 15 → FPGA 92) |
| NSTATUS goes low during loading | bit errors on DATA0 or DCLK, or the wrong image | DATA0 (header 33 → 13), DCLK (header 18 → 12); bad joints on the FPGA |
| CONF_DONE stays low after loading | the bitstream did not arrive completely | DATA0, DCLK; the .rbf must be for Cyclone 10 LP |
| both images are refused | rbtest tried CL016 and CL025 | DATA0/DCLK; check that the .rbf files are not damaged |

## Layer 2: SPI registers

| Message | Likely cause | Measure |
|---|---|---|
| ID reads 0x00000000 | MISO stuck low | MISO between header 21 (BCM9) and the FPGA |
| ID reads 0xFFFFFFFF | MISO floating, or the FPGA does not answer | MISO; SCLK (header 23); CE0/CE1 (header 24/26) |
| some ID bits wrong | MISO marginal or SCLK too fast | try `-f 100000`; the joints of MISO and SCLK |
| scratch read-back errors | MOSI | MOSI between header 19 (BCM10) and the FPGA |
| CESTAT shows the wrong CE | CE0 and CE1 swapped or shorted | header 24 and 26 |
| SPI not available | SPI0 occupied or switched off | `dtparam=spi=on`, or use `--spi gpio` |

## Layer 3: Pi clock

| Message | Likely cause | Measure |
|---|---|---|
| GPCLK2 does not appear on BCM6 | another overlay uses BCM6 | scope on header 31 |
| Pi clock does not reach FPGA pin 54 | open or short between header 31 and FPGA 54 | continuity header 31 → FPGA 54 |
| no CLKOUT1 (WARN) | the AD9866 gives no clock; layer 5 finds out why | see layer 5 |

## Layer 4: Pi pins

Per line, rbtest says: always 0, always 1, follows another line (short), or unreliable. Header pin and FPGA pin are in the message.

| Message | Likely cause |
|---|---|
| always 0 / always 1 | open joint on the FPGA or the header, or short to GND / 3V3 |
| follows BCMx | solder bridge between the two lines (often neighbouring FPGA pins) |
| unreliable | marginal joint; press gently on the FPGA while running the test again |

## Layer 5: AD9866 clock and SPI

The clock chain: TCXO X400 (38.4 MHz) → AD9866 OSCIN pin 57 (via C438) → PLL in the AD9866 → CLKOUT1 → FPGA pin 53 (and 69).

| Message | Likely cause | Measure |
|---|---|---|
| no clock and no SPI answer from the AD9866 | no supply, or stuck in reset | the AD9866 supplies (see below); RESET (FPGA 114 → AD9866) must be high |
| no clock, SPI answer incorrect | supply or SPI lines | SEN/SCLK/SDIO/SDO (FPGA 65–68) |
| OSCIN comes in, but the AD9866 makes no clock of it | the clock part of the AD9866 | CLKVDD pin 58; decoupling |
| clock only comes when reg 0x02 switches everything on: PWR_DWN is high | PWR_DWN not on GND | AD9866 pin 62 and pin 54 (CONFIG) must both be 0 V |
| the AD9866 makes no internal clock; SPI does work | exposed pad (EPAD) not soldered to GND, CLKVSS pin 55, or the AD9866 itself | first: CLKVDD pin 58 = 3.3 V, 38.4 MHz on pin 57; then see [Repair with --monitor](rbtest-repair-with-monitor) |
| CLKOUT1 stays 76.8 MHz: the RESET pulse does not arrive | RESET line | FPGA 114 → AD9866 |
| CLKOUT1 after reset not 38.4 MHz | MODE or CONFIG, or wrong TCXO | MODE (FPGA 111); CONFIG on GND |
| TCXO far off (WARN) | wrong or damaged TCXO | X400 |
| CLKOUT1 stays 38.4 MHz after writing reg 0x04 | writing to the AD9866 does not arrive | SEN (65), SCLK (66), SDIO (68) |
| SDO always 0xFF / always 0x00 | SDO open / stuck low | SDO (AD9866 → FPGA 67) |
| test PLL does not lock | CLKOUT1 unstable, or FPGA supplies not clean | pin 53; the 1V2 and 2V5 of the FPGA |

AD9866 supplies, all from 3V3B through a ferrite bead:

| Supply | AD9866 pin | Ferrite |
|---|---|---|
| DVDD | 60 | FB402 |
| CLKVDD | 58 | FB404 |
| AVDD | 35, 40 | FB403 |
| AVDD3 | 43 | FB405 |
| TCXO | – | FB406 |

## Layer 6: AD9866 data bus

The AD9866 is put in digital loopback; the FPGA sends 12-bit words as two 6-bit nibbles and reads them back. Bit k and bit k+6 share bus line k, so the message names both the TX pin and the RX pin of that line.

| Message | Likely cause | Measure |
|---|---|---|
| no RX words arrive | RXSYNC or TXSYNC | FPGA 77 (RXSYNC), 76 (TXSYNC) |
| RX words always 0, also with TXQUIET high | loopback does not arrive or TXSYNC | TXSYNC (76), TXQUIET (72) |
| nibbles swapped | word synchronisation one nibble off | TXSYNC (76), RXSYNC (77) |
| line k reads 0 / reads 1 | open or short on that line | TX[k]: FPGA 99, 100, 101, 103, 105, 106; RX[k]: FPGA 80, 83, 85, 86, 87, 98 |
| static OK, dynamic errors | timing or signal quality | marginal joints on the bus lines |

## Layer 7: RX path

Run without antenna. The digital bus is already proven in layer 6, so a failure here is in the analogue part.

| Message | Likely cause | Measure |
|---|---|---|
| the noise does not change with the PGA gain | RX input, input filter or PGA | RX+/RX− input, the filter, AVDD (35/40) |
| ADC bit does not move | that bit is stuck (inside the AD9866, rare) | – |
| clipping already at −12 dB (WARN) | strong signal on the input | remove the antenna |
| DC offset large (WARN) | offset calibration or input | compare with the reference values |

## Layer 8: I/O lines and TX tone

| Message | Likely cause |
|---|---|
| output reads back wrong | short to 3V3 or GND on that line (PTT internal/external, envelope PA/bias) |
| input low at rest (WARN) | key pressed, or short to GND (tip, ring, CW L, CW R) |
| TX tone not visible on RX (`--tx-active`) | TX path: TxDAC, IAMP, TX filter, or the relay/PTT path |
