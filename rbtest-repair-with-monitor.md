# Repair with rbtest --monitor

Some faults come and go: a board works when cold and stops when warm, or works only when you press on a chip. That is almost always a marginal solder joint. `rbtest --monitor` helps to find those.

> Repairs are at your own cost and risk.

## What the monitor does

```
sudo rbtest --monitor
```

rbtest first runs layers 0–3 (loading, SPI, Pi clock). Then it sets the AD9866 to CLKOUT1 = 76.8 MHz, as in layer 5, and measures every second:

- CLKOUT1 on FPGA pin 53 and RXCLK on pin 71;
- the SPI to the AD9866 (write and read back a register);
- whether the AD9866 still has its settings. If not, the AD9866 has restarted (supply or RESET briefly gone); rbtest reports that and sets it up again.

Each line shows a state: `OK`, `GEEN KLOK` (no clock), `AD9866 HERSTART` (restarted), `AFWIJKENDE KLOK` (wrong frequency) or `GEEN SPI` (no SPI). When the state changes, the line also shows how long the previous state lasted. Stop with Ctrl-C; you then get a summary.

## Finding a heat-sensitive joint

1. Start `sudo rbtest --monitor`.
2. Cool the AD9866 with freeze spray (or an ice cube in a plastic bag).
3. Then warm it carefully with a hair dryer.
4. Watch the state:
   - the clock disappears when warm and comes back when cooled: a heat-sensitive joint (often the exposed pad, see below);
   - the clock stays away while the SPI stays OK: more likely the AD9866 itself;
   - `AD9866 HERSTART`: the supply or RESET is briefly interrupted; check the ferrites FB402–FB406 and the RESET line.

## The exposed pad (EPAD) of the AD9866

The AD9866 is a 64-lead LFCSP with a large exposed pad under the chip. That pad is both a ground connection and the main path for heat. When it is not properly soldered, the AD9866 can still answer on SPI but make no clock, or work cold and fail warm. On boards from other sellers this is a common fault.

The pad cannot be reached with a soldering iron from above. Options, from least to most invasive:

1. **Through the vias from the bottom.** If there are open vias under the pad, flux and solder with a wide tip can flow through. On many boards the vias are covered with solder mask (tented) and the ground plane takes the heat away; then this does not work.
2. **Hot air from above.**
   - Take the board off the Pi.
   - Cover the parts around it with Kapton or aluminium tape, especially the TCXO (X400).
   - Put flux around the chip.
   - Preheat from below (100–150 °C) if you can. Then you need less heat from above.
   - Use about 330–360 °C air with moderate flow, and keep the nozzle moving.
   - The pad melts last. When the pins look shiny, continue for another 15–20 s.
   - When everything is molten, the chip settles slightly or centres itself when you tap it very lightly from the side. Never press on the chip.
   - Let it cool without moving it.
3. **Remove and resolder.** Remove the chip with hot air, clean the pads, put fresh solder paste on the exposed pad in a window pattern (not the whole area, too much solder lifts the chip) and a thin layer on the pin pads. Reflow as in 2. You can also see whether there was any solder on the pad before.

Notes:

- The chip body should not go above about 260 °C. The air temperature is higher than what the chip reaches, but avoid long heating and repeated attempts without cooling down in between.
- Mixing in leaded solder (63/37, melts at 183 °C) lowers the temperature you need.
- A board that has been stored a long time can have moisture in the package. A few hours at 100–125 °C before reflow prevents cracks.

After the repair: check for bridges with a magnifier (especially around AD9866 pins 53–64), measure the AD9866 supplies (pins 58, 60, 35/40, 43) for shorts to GND, and run `sudo rbtest` again.

## Example: a 10CL016 board without AD9866 clock

What rbtest showed:

- layers 0–4: PASS (the FPGA loads, SPI and Pi clock work, all Pi pins OK);
- layer 5: *de AD9866 maakt geen interne klok; de SPI werkt wel* (the AD9866 makes no internal clock; the SPI does work).

What rbtest had already ruled out:

- the SPI to the AD9866 works (write and read back), so DVDD and RESET are fine;
- also with OSCIN passed straight to RXCLK, no clock comes out;
- also with all blocks switched on via reg 0x02 no clock, so PWR_DWN is not the cause.

What was measured by hand:

- 38.4 MHz on OSCIN (pin 57): the TCXO works;
- CLKVDD (pin 58) = 3.3 V;
- CLKVSS (pin 55) = GND.

What remained: the exposed pad not properly soldered to ground, or the AD9866 itself. Touching up with a soldering iron gave contact for a short time, but the joint failed again once the chip got warm: a marginal joint. Next step: a proper reflow of the exposed pad with enough solder, and checking with `--monitor` while cooling and warming.
