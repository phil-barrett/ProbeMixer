# ProbeMixer

ProbeMixer is designed to allow multiple simple switches or NPN current sinking sensors that are Normally Open or Normally Closed to share a single probe input line. It is also designed to support 5, 12 or 24V power and have separate but combinable power zones for input and output.

ProbeMixer supports 3 input devices: A touch probe, a 3D probe and a tool setter probe (with overtravel signal as the fourth input).  The first 3 are combined into a single probe output signal that behaves as an N.O. signal.  N.C. input signals are inverted via a configuration jumper header.  The tool setter overtravel input is output on a separate line to allow use as an emergency stop input.

ProbeMixer is not designed to support PNP sensors.

![ProbeMixer V0.95](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer098-dims.jpg)

## Dec 26, 2026 - ProbeMixer Mini evolution

I have continued to refine the design of the the Probe Mixer. I made the following changes:
- Changed the configuration from pin headers to a DIP switch.
- Allowed inverting the output signal so it could be viewed as N.C.
- Added 3.5 mm stereo jacks for touch and 3D probes.
- Added alternative touch and 3D probe pin header inputs.
- Increase the size of input indicator LEDs and positioned them for clear ports in a case.
- Changed the output and Tool Setter connectors to JST-PH (2 mm).

I've always had a love/hate relationship with pin headers and shorting plugs. While cheap and simple the plugs can get lost.  DIP switches are a better way to go but required a complete redesign of the inverting circuit. Now, a simple switch setting controls N.C. vs N.O. I consider this a superior way to configure the mixing function. Note that the exact DIP switch has not been selected yet so the board graphics will change to match and 3D model will be updated.

Inverting the output signal allows using an N.C. connection. If the wire is damaged the controller will see it as open and thus refuse to move the tool head. Thus, preventing probe destruction.

The stereo jacks are to make it easy to use "transient" connected probes.  Generally, these kind of probes are only connected when actually probing.

The probe input indicator LEDs were made larger and brighter. There were also spaced farther apart for view ports in a case lid. The idea is that there needs to be shrouds so that a given LED light only goes to its intended view port.

A Tool Setter is usually permanently connected to the controller so it can be connected via the JST style connector.

I've also started designing a case for the ProbeMixer. The idea is that it would mount on the Z Assembly and this the Touch and 3D Probes ports would be available at that point and use relatively short cables. Both kind of probes live in a drawer and I only bring them out when setting up a job. The top half of the case is more complex and I will design it (or have Claude do it) when I get the final boards. It is my intent that the case top will have labels. There wasn't enough space on the PCB to label the configuration switches. I did add that information to the bottom of the PCB.

![ProbeMixer V0.95](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMIxer%20Mini%20v098%20%2B%20Case%20lower%20half.jpeg)

![ProbeMixer V0.95](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer098-bottom.jpg)


## Dec 11, 2026 - ProbeMixer Mini

I've been thinking about how I would install and use ProbeMixer. One thought I had was that it might be desirable to mount it on the CNC Router's Z assembly. This allows easy access for 3D and Touch Probes. A Tool Setter would still have be wired through the cable chains but that tends to be wired in and not moved and touch and 3D probes usage is often transient.  For this application, space is at a premium so I designed a version that is 40x56 mm. I'm calling it ProbeMixer Mini. I dropped the power configurability and a few other things but it has most of the original ProbeMixer features. The Mini runs at one voltage, 12V or 24V, and does not support 5V operation. I am still tweaking the design and may change the I/O connectors but these images show the basic idea. I will design a 3D printable case for it.

![ProbeMixer V0.97](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixerMini097.jpg)
![ProbeMixer V0.97](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixerMini097-DIMS.jpg)
![ProbeMixer V0.97](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixerMini097-angle.jpg)

## Dec 10, 2026

Edited PCB layout to incorporate the regulator changes and bumped version number. Also, got rid of the clunky screw terminal model and had Claude build one closer to the actual part. Here's the new board model.

![ProbeMixer V0.97](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer097.jpg)

![ProbeMixer V0.97](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer097-angle.jpg)

## Nov 20, 2026

Continued testing of the probe mixer. It is looking pretty good. Mixing NC and NO probes works correctly. I may do another test build run to validate the voltage regulator fix as well a few more tweaks before first manufacturing run. At this point to holiday season is starting to tax my time so it looks like February 2027 before first product availability.

## Nov 12, 2026

Received V0.95 boards back from the PCB house. Clearly I need to be less trusting of KiCAD footprints. The voltage regulator I used had the inputs and outputs reversed. First power up at 12V fried all the 5V ICs. It really was my own fault for not verifying the footprint of a chip I haven't used before. Fortunately, I had 5 boards made so a little emergency rework with an ugly hack got the second board up and running at 12V. And yes, it works exactly the way it should. Very happy, indeed. I need to do testing at 5V and 24V as well as testing with a number of different probe types. 

## Oct 25, 2026

Sigh, after testing a lot more with the V0.91 board, I have concluded that my original design is too flawed. The use of so many pull up resistors makes it hard to balance all my requirements, especially 5, 12 and 24V support. I could go on but suffice it to say, this design is not workable. So, I have pivoted to a different approach. Do the probe mixing within a 5V (maybe 3.3V) core and use optos to translate in and out of the core.  Optos make for reasonably simple and isolated voltage translation. This requires a voltage regulator that can handle up to 24V but the overall current draw is so small, I can get away with using a simple LDO. This points to using 5V for the core to minimize the LDO's power dissipation. More info forthcoming soon.

In hindsight, this should have been obvious. Chalk it up to learning.

## Oct 21, 2026

Made a few changes to the design.  Foremost, reorganized the Tool Setter input to assume shared VCC and Gnd. Modified Output section to allow board level configuration of which probe outputs connect to which screw terminal. Tweaked resister values. Also added warning for the 5V older jumpers. A bit more testing an it will be ready to send off for the next prototype.

## Aug 29, 2026

Created DIN Rail brackets (via my parametric DIN Rail generator) for ProbeMixer.  Fixed dimension errors on mounting holes. Uploaded new photos/renderings.

![DIN Rail brackets w/ProbeMixer](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer%20V0.91%20wDIN%20Rail%20Brackets.jpeg)

### Power options for ProbeMixer

Probemixer was designed to support multiple power options.  The input and output sections can be powered separately. It supports 5V, 12V and 24V on either. Typically, The input section will be powered to match the probe peripherals and the output section powered to match the input of the CNC controller board.

For example, using ProbeMixer with a 5V device like an Arduino, one would use 5V for the output section and power the input section with the voltage recommended for the probes.

Note, that 5V on the input section requires closing the solder jumpers to reduce the resistance for the opto-isolators.  This creates some risks. Specifically, a ProbeMixer set up for 5V inputs will not tolerate 12 or 24V power. That WILL damage the board. Fortunately, there are few powered probes that require 5V.

### Usage Scenario

People have asked how they would use this board. I have a 3D probe and a touch (contact) probe.  The 3D probe is an NC device and the touch probe is (by it's nature) is NO.  So, I can't wire them together and have to swap them out to use them. The 3D probe is great for finding edges and making height maps. I use the appropriate probing option in the GCode Sender (ioSender in this case). The touch probe is good for finding the workpiece surface height and I use the probing option in ioSender for that. Using the mixer, I can have both wired in and not have to remember to switch them. 

![NO Touch and NC 3D probes](https://github.com/phil-barrett/ProbeMixer/blob/main/Photos/ProbeMixer%20scenario%201.jpg)


## Aug 28, 2026

V0.91 sent off for small test build. Expect boards back in 7-10 days.
