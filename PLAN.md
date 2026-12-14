# Plan: smart Zipro Jogger

## Goal

Read belt speed from the treadmill and expose it over Bluetooth LE as a Running Speed and Cadence sensor (RSC), the profile a Garmin watch knows as a foot pod, so a Garmin watch or Zwift can pair with it. Read-only speed for v1.

A Garmin watch pairs an RSC sensor natively and ignores the speed of an FTMS treadmill; Zwift accepts both. Findings and sources are in [RESEARCH.md](RESEARCH.md). Existing projects cover the BLE side (compared in [PRIOR-ART.md](PRIOR-ART.md)); the ESP32-C3 (BLE 5) is enough. The unknowns are on the treadmill side, so the investigation comes first.

The stock console already shows speed, so a speed sensor exists. Preferred plan: tap that signal through an optocoupler into the ESP32. Fallback: add a hall sensor and magnet on the front roller.

## Investigation steps

### 0. Desk research
- Read JOGGER.pdf: parts list and exploded view. Look for a speed sensor entry (reed / hall / "czujnik") and the console-to-controller cable (wire count).
- The Zipro Dream uses a `PCB-ZYXK9-xxx` motor controller; note the Jogger's board markings for comparison with repair threads.
- Pick an existing RSC implementation to adapt; the candidates are compared in [PRIOR-ART.md](PRIOR-ART.md), section 6. Do not write the service from scratch.

### Findings from the manual (JOGGER.pdf)
- The manual does not describe the motor control wiring. The parts list has a control board (part 34), motor (36) and a lower cable (61), no speed sensor entry.
- The error table confirms the layout: a separate speed sensor with its own plug (E03: no signal from the speed sensor for 15 s), and a comm link between the console and the controller (E04, E13: wires between console and controller). E13 also says the console "does not receive a signal from the drive".
- Specs: 1-16 km/h, no incline, speed buttons on the console and both handrails.
- The drawings (packaging, folding, belt lubrication) show no sensor or wiring. The English troubleshooting adds a separate "motor cable", so expect at least three cable groups: motor, speed sensor, console-to-controller.
- The Polish section mentions Bluetooth with the FitShow app. This unit has no Bluetooth module, so that is not usable as is. On another FitShow treadmill the module talked to the treadmill board over UART at 4800 baud (see RESEARCH.md). Worth a glance at the console PCB for an unpopulated BT module: its pads would be a second possible speed source.
- The manual of the Tekno, another Zipro treadmill, lists a speed sensor (part 60, "Sensor 400") and a magnetic ring (part 61) ([TEKNO.pdf](http://www.zipro.pl/cms/manuals/TEKNO.pdf)). The Jogger manual lists neither. If the Jogger shares the design, its sensor reads a magnetic ring on a roller, which gives step 2 something to look for.

### Findings from prior art (PRIOR-ART.md)
- RSC Feature belongs in the table. Every build with a report of a working Garmin pairing has it; the two builds without it are the ones where the watch shows 0.0. mobilars/RSC is one of them, so it is not a base to adapt.
- OpenTread taps the stock reed line directly, with the console still connected, and was tested with a Forerunner 955. The line idles near 3.2 V and drops to 0 V when the reed closes. It uses no optocoupler.
- Cadence reports from other projects conflict: a COROS watch doubles the cadence byte and ignores the pod's speed while cadence is 0; for Garmin, one project reports doubling and another's numbers rule it out. A Forerunner 955 takes speed from a pod that sends 0.
- zwack (PC, Node.js) or the `rsc_server` emulator from thomas-god/treadmill can play the foot pod, so the watch can be tested before our firmware exists.
- Calibrate against a measured distance, not the console: OpenTread's stock console overstates distance by about 14 %. If the stock sensor gives one pulse per roller revolution, near the Jogger's 1 km/h minimum the speed can refresh only about once a second. Debounce windows in use: 5 ms open before a pulse counts and 20 ms between pulses (OpenTread), or 80 % of the shortest possible lap (ESP32-treadmill-speed). Details in PRIOR-ART.md, section 7.

### 1. Safety
- Unplug and wait several minutes before touching the motor controller area. Its DC bus capacitors hold mains-rectified voltage.
- Probe only sensor lines and the console cable. No probing of mains or motor wires.

### 2. Physical inspection
- Open the console and the motor hood. Photo every board and connector, note wire colors.
- Find the speed sensor. 2 wires: likely reed. 3 wires: hall or optical. Note its location (front roller or motor pulley).
- Count the wires between console and controller. Plain pulses or a serial/PWM protocol decides how hard a tap is.

### 3. Identify the sensor electrically (multimeter)
- Reed: measure resistance across the leads, pass a magnet by hand, confirm open/closed toggle. Contact bounce is normal.
- Hall/optical: measure supply and output voltage. Expect 5 V, verify.
- Check whether sensor ground is the console ground. This decides optocoupler placement (series or parallel).

### 4. Capture the signal (logic analyzer)
- Belt off, turn the belt by hand: one clean pulse per magnet pass. Count magnets per roller revolution. If the roller carries a magnetic ring, count the pulses per revolution instead.
- Run at several speed settings, record frequency at each. Build the table: displayed speed -> Hz.
- If the console-to-controller line carries data, capture it too. Decoding it is optional, only if the sensor tap is unusable.

### 5. Decide the speed source
- Tap stock sensor (preferred): optocoupler into an ESP32 GPIO interrupt. Stock console keeps working.
- Own sensor (fallback): hall sensor plus magnet on the front roller. A reed switch beside the magnet gives the same pulse and needs no supply; it is what most of the projects in PRIOR-ART.md used. The common A3144 hall switch needs a 5 V supply.

### 6. Compute speed
- Distance per pulse = front roller circumference / pulses per roller revolution.
- Speed = distance per pulse / time between pulses, smoothed over a window. Report 0 when pulses stop (timeout).
- Cross-check against the step 4 table. The console display is a rough guide only: one project's console overstated distance by 14 %.

### 7. BLE bring-up (bench, in parallel with steps 2-6)
- Flash the RSC sketch on the C3. Verify with nRF Connect: Running Speed and Cadence service with RSC Measurement (notify) and RSC Feature (read); the measurement carries speed in m/s (1/256 resolution) and a cadence byte.
- Advertise appearance 0x0440 (Generic Running Walking Sensor). One project reports Garmin stopped discovering its sensor with it set and three report pairings with it set or absent, so drop it if the watch does not list the sensor.
- Pair with the Garmin and with Zwift before wiring anything into the treadmill, so BLE and wiring problems stay separate.
- On the Garmin, set the sensor's Speed and Distance to Indoor and check that pace follows the speed being sent.
- Send cadence 0, 85 and 170, and note what the watch shows for cadence and whether pace still follows. The values tell apart a watch that doubles the byte from one that shows it as sent, and 0 shows whether speed survives without cadence. This decides what the firmware puts in the cadence byte.

## Deliverables of the investigation
- Wire table: color, function, voltage, signal type.
- Speed-to-Hz calibration table.
- Decision: tap vs own sensor, optocoupler placement.
- Cadence decision: send 0, or an estimate from speed.

## Order of work
1. Steps 0 and 7 in parallel.
2. Steps 1-4 in one session on the machine.
3. Steps 5-6 and wiring.

## Future goals
- Measured cadence in the RSC cadence field. Needs an accelerometer on the treadmill that picks up foot strikes (the NPE Runn derives cadence from a motion sensor); the options and wiring are researched in [ACCELEROMETER.md](ACCELEROMETER.md), including the console-on-folding-columns geometry found in JOGGER.pdf. Until then the field holds what the step 7 test decides. The only other prior art is one DIY post with an MPU6050 on the deck; the Runn's maker warns that a cushioned deck, which the Jogger has, weakens the signal (PRIOR-ART.md, section 7).
- Add an FTMS treadmill service next to RSC, as the NPE Runn does (lefty01/ESP32_TTGO_FTMS, eborchardt/bleFTMS cover that side), then speed control from Zwift over the FTMS control point. Garmin does not use FTMS treadmill data. Stretch goal.
