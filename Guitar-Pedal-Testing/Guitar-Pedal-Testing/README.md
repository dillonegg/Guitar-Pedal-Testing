# Guitar distortion pedal testing

A few of my friends play guitar. After seeing someone build a distortion pedal, I wanted to find out how much I could change the shape of a note while keeping its pitch recognizable.

I used a signal generator in Tinkercad and ran transient simulations in LTspice. I haven’t built the pedal because I don’t own a guitar or have the quarter-inch jacks to connect a guitar and amp. All measurements here come from simulations.

## 01 · Set the gain range

![Non-inverting 741 stage, opposing diodes, volume potentiometer and bypass switch](01-circuit/schematic.png)

I used a 100 nF input capacitor to block DC and a 470 kΩ resistor to give the non-inverting input a path to ground. I powered the 741 from ±9 V in Tinkercad. The drawing omits the supply pins.

I put a 100 kΩ drive potentiometer in series with a 10 kΩ feedback resistor. With 10 kΩ from the inverting input to ground, the ideal closed-loop gain is **1 + Rf / Rg**. That gave me a range of 2× to 12×. A 4.7 kΩ resistor limits current through the two opposing diodes. The 100 kΩ volume control sets the level after clipping.

## 02 · Establish a bypass reference in Tinkercad

I set the generator to a 440 Hz sine wave at 200 mV peak to peak. I switched between bypass and effect while keeping the generator settings fixed. I used the lower scope for the input and the upper scope for the output.

[Open the Tinkercad project](https://www.tinkercad.com/things/gkGPVwfBUDR) · [View the circuit capture](02-tinkercad/circuit.png)

| Bypass · 400 mV span | Effect · 1 V span |
|---|---|
| ![Bypass trace](02-tinkercad/bypass.png) | ![Clipped trace](02-tinkercad/effect.png) |

The two captures use different vertical scales. I compared the spacing between peaks using the same 0.5 ms per division time base. One cycle occupied about 4.5 divisions, giving 2.25 ms or roughly 444 Hz. I used the SPICE output crossings for a more precise reading.

## 03 · Isolate the clipping stage

I started with a [full-drive SPICE model](03-spice/DiodeDrive.cir) in ngspice. I used a linear voltage-controlled source with an open-loop gain of 100,000 to approximate the amplifier. The model leaves out the 741’s supply limits and slew rate. It represents full volume with a 100 kΩ load.

I compared the signal immediately before the 4.7 kΩ resistor with the signal at the diode pair. This let me see how much of the amplified wave the diodes clipped.

## 04 · Compare three drive settings in LTspice

I added voltage and period measurements to the [LTspice test file](04-ltspice/Pedal_Test.cir). Each plot shows the input in green, the amplifier output in blue and the clipped output in red. The vertical scale changes between runs.

### Low drive

The blue trace reaches about ±0.2 V. The red trace follows it closely and still looks sinusoidal.

![Low drive](04-ltspice/low.png)

### Medium drive

The blue peaks reach about ±0.6 V. The output starts to round off near ±0.43 V as the diodes conduct more current.

![Medium drive](04-ltspice/medium.png)

### Full drive

The amplifier reaches approximately ±1.2 V. The output stays near ±0.5 V for a larger portion of each cycle, producing the flat tops and bottoms in the red trace.

![Full drive](04-ltspice/full.png)

### Repeat the comparison

1. Open `04-ltspice/Pedal_Test.cir` in LTspice and run the transient analysis. The source amplitude is 0.1 V peak, equivalent to 0.2 V peak to peak.
2. Add traces `V(in)`, `V(amp)` and `V(out)`. The simulation runs for 15 ms with a maximum time step of 2 µs.
3. Change the last value on the line `Rf amp minus 110k` and rerun. Use 10k for 2×, 50k for 6× and 110k for 12×. These are calculated settings to reproduce the approximate plotted gains. Only the full-drive netlist is archived.
4. Restore 110k and open the SPICE output log with Ctrl+L. Compare the results with the reference below.

## 05 · Check the full-drive measurements

![Measurement excerpt from the LTspice output log](05-results/log.png)

| Measurement | LTspice result |
|---|---:|
| Source | 0.200 Vpp |
| Amplifier output | 2.400 Vpp |
| Output after diodes | 0.993 Vpp |
| Output period | 2.273 ms |
| Output frequency | 440.02 Hz |

I divided the amplifier voltage by the input voltage and got 2.400 / 0.200 = **12×**, which agreed with the resistor calculation. The diodes reduced the peak-to-peak voltage by about **59%** relative to the amplifier output. The output still repeated at approximately 440 Hz.

The voltage measurements use the 10–15 ms interval. The period comes from successive rising zero crossings. The first two plots are visual estimates. The [measurement table](05-results/measurements.csv) contains only the logged full-drive run.

## Next bench test

I would start with the same 440 Hz source and probe both sides of the 4.7 kΩ resistor with a two-channel oscilloscope. I would compare the clipping voltage and symmetry against the model before connecting a guitar.
