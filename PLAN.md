# Plan: smart Zipro Jogger

## Goal

Read belt speed from the treadmill and expose it over Bluetooth LE as a Fitness Machine (FTMS) treadmill, so a Garmin watch or Zwift can pair with it. Read-only speed for v1.

Both Garmin and Zwift speak FTMS to treadmills. Existing ESP32 FTMS projects (lefty01/ESP32_TTGO_FTMS, eborchardt/bleFTMS, mobilars/RSC) cover the BLE side; the ESP32-C3 (BLE 5) is enough. The unknowns are on the treadmill side, so the investigation comes first.

The stock console already shows speed, so a speed sensor exists. Preferred plan: tap that signal through an optocoupler into the ESP32. Fallback: add a hall sensor and magnet on the front roller.

## Investigation steps

### 0. Desk research
- Read JOGGER.pdf: parts list and exploded view. Look for a speed sensor entry (reed / hall / "czujnik") and the console-to-controller cable (wire count).
- The Zipro Dream uses a `PCB-ZYXK9-xxx` motor controller; note the Jogger's board markings for comparison with repair threads.
- Pick an existing FTMS sketch to adapt. Do not write FTMS from scratch.

### Findings from the manual (JOGGER.pdf)
- The manual does not describe the motor control wiring. The parts list has a control board (part 34), motor (36) and a lower cable (61), no speed sensor entry.
- The error table confirms the layout: a separate speed sensor with its own plug (E03: no signal from the speed sensor for 15 s), and a comm link between the console and the controller (E04, E13: wires between console and controller). E13 also says the console "does not receive a signal from the drive".
- Specs: 1-16 km/h, no incline, speed buttons on the console and both handrails.
- The drawings (packaging, folding, belt lubrication) show no sensor or wiring. The English troubleshooting adds a separate "motor cable", so expect at least three cable groups: motor, speed sensor, console-to-controller.
- The Polish section mentions Bluetooth with the FitShow app. FitShow is a proprietary protocol, not FTMS, and this unit has no Bluetooth, so it is not useful. Still worth a glance at the console PCB for an unpopulated BT module.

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
- Belt off, turn the belt by hand: one clean pulse per magnet pass. Count magnets per roller revolution.
- Run at several speed settings, record frequency at each. Build the table: displayed speed -> Hz.
- If the console-to-controller line carries data, capture it too. Decoding it is optional, only if the sensor tap is unusable.

### 5. Decide the speed source
- Tap stock sensor (preferred): optocoupler into an ESP32 GPIO interrupt. Stock console keeps working.
- Own sensor (fallback): hall sensor plus magnet on the front roller.

### 6. Compute speed
- Distance per pulse = front roller circumference / pulses per roller revolution.
- Speed = distance per pulse / time between pulses, smoothed over a window. Report 0 when pulses stop (timeout).
- Cross-check against the step 4 table and the console display.

### 7. BLE bring-up (bench, in parallel with steps 2-6)
- Flash the FTMS sketch on the C3. Verify with nRF Connect: Fitness Machine service with Treadmill Data characteristic (speed in m/s, 0.01 resolution).
- Pair with the Garmin and with Zwift before wiring anything into the treadmill, so BLE and wiring problems stay separate.

## Deliverables of the investigation
- Wire table: color, function, voltage, signal type.
- Speed-to-Hz calibration table.
- Decision: tap vs own sensor, optocoupler placement.

## Order of work
1. Steps 0 and 7 in parallel.
2. Steps 1-4 in one session on the machine.
3. Steps 5-6 and wiring.

## Future goals
- Cadence via FTMS Treadmill Data (Zwift benefits; Garmin records wrist cadence anyway). Needs an accelerometer.
- Speed control from Zwift or Garmin (FTMS control point). Stretch goal.
