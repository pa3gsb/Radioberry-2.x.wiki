# Radioberry board diagnostics (rbtest)

`rbtest` checks a Radioberry board on a Raspberry Pi 5, step by step, from the FPGA configuration lines up to the RX and TX path of the AD9866. It stops at the first failure and tells you the most likely cause and where to measure first.

> The Radioberry is open hardware and open software. Boards from other sellers are not supported by the designer. rbtest helps you find out yourself what is wrong; repairs are at your own cost and risk.

## What you need

- A Raspberry Pi 5 with the Radioberry board on it.
- The Radioberry image, or Raspberry Pi OS (64-bit) with rbtest installed.
- No antenna on the RX input (or a 50 Ω load).
- Only for `--tx-active`: a dummy load on the TX output.
- For repairs: a multimeter, and preferably a scope or frequency counter.

## Installing

rbtest is already on the Radioberry image. To install it yourself, from the folder `SBC/rpi-5/diagnostics/rbtest` of the Radioberry-2.x repository:

```
sudo bash install.sh
```

This builds rbtest on the Pi and installs:

- `/usr/local/bin/rbtest`
- `/usr/local/share/rbtest/images/rbdiag_cl016.rbf` and `rbdiag_cl025.rbf` (the test gateware)

## Running

```
sudo rbtest --forum -j report.json
```

- rbtest loads its own test gateware into the FPGA. It detects by itself whether the board has a 10CL016 or a 10CL025.
- The Radioberry driver uses the same SPI and GPIO lines. rbtest stops the radioberry service and the driver first, and puts them back after the test. The driver then loads the normal gateware again. If that fails (for example on a broken board), reboot the Pi.
- `--forum` prints a short summary at the end that you can share. `-j` writes the full report as JSON.
- Each failure has a `hint:` line with the likely cause and the first measuring point.

Useful options:

| Option | What it does |
|---|---|
| `-l N` | test up to and including layer N |
| `-c` | do not stop at the first FAIL |
| `-d cl016` / `-d cl025` | force the FPGA type |
| `--monitor` | watch the AD9866 clock every second, for loose and heat-sensitive solder joints (see [Repair with --monitor](rbtest-repair-with-monitor)) |
| `--tx-active` | also test the TX path: test tone, PTT internal and envelope. **Connect a dummy load first.** |
| `--keep-driver-off` | leave the Radioberry driver stopped after the test |
| `-r DIR` | save the raw RX samples as CSV |
| `-v` | more output |

## The layers

Each layer builds on the one before. A failure in a low layer makes the higher layers pointless, which is why rbtest stops there.

| Layer | Name | What it proves |
|---|---|---|
| 0 | preparation | the driver is stopped; the configuration lines are free; DATA0 and DCLK are not shorted |
| 1, 1b | loading the FPGA | passive serial configuration works (NCONFIG, NSTATUS, CONF_DONE, DATA0, DCLK); FPGA type |
| 2 | SPI registers | the SPI between Pi and FPGA works on CE0 and CE1 (MOSI, MISO, SCLK, CE) |
| 3 | Pi clock | the Pi delivers 10 MHz (GPCLK2, BCM6) to FPGA pin 54; heartbeats come back |
| 4 | Pi pins | 12 Pi lines to the FPGA work in both directions; no opens, no shorts |
| 5 | AD9866 reset | RESET reaches the AD9866; CLKOUT1 comes out of the AD9866 |
| 5a | TCXO via RXCLK | the 38.4 MHz TCXO reaches the AD9866 and is within tolerance |
| 5b | AD9866 SPI write | writing to the AD9866 works (CLKOUT1 goes to 76.8 MHz) |
| 5c | AD9866 read-back | reading from the AD9866 via SDO works |
| 5d | FPGA PLL | the FPGA PLL locks on CLKOUT1 and gives the right frequencies |
| 6 | AD9866 data bus | the 6-bit TX and RX bus and TXSYNC/RXSYNC work (digital loopback in the AD9866) |
| 7 | RX path | ADC, PGA and RX input work: noise follows the gain, all ADC bits move |
| 8, 8a | I/O lines, TX tone | PTT, envelope, CW and tip/ring lines; with `--tx-active` a test tone through the TX path |

What to do with a FAIL: see [From FAIL to measuring point](rbtest-from-FAIL-to-measuring-point).

## Reference values

Measured on a good board with a 10CL025, without antenna. Your values will differ somewhat; large differences are worth a look.

| What | Value |
|---|---|
| TCXO compared to the Pi crystal | +46 to +50 ppm (changes with warm-up; most of it is the Pi crystal) |
| RX noise at −12 dB PGA | 1.2 LSB RMS |
| RX noise at +48 dB PGA | 22.8 LSB RMS |
| DC offset (−12 / +12 / +36 / +48 dB) | −11.5 / −2 / −23.8 / −67.8 LSB |
| Spurious lines on RX | 1.931 MHz and its 4th harmonic 7.725 MHz (about 20 dB above the noise floor) |
| TX tone 7.1 MHz on RX at +48 dB (`--tx-active`) | +20 dB |

## Sharing a report

`--forum` prints a block between two cut lines: the rbtest version, Pi model, OS, kernel, FPGA type, one line per layer and the hints for each WARN or FAIL. It does not contain the serial number of the Pi. You can paste this block when you ask other users for help.
