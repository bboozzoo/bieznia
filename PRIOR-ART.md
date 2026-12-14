# Prior art: projects that implement RSC

Desk research from 2026-12-14. The open projects found that broadcast the Running Speed and Cadence service (RSC), what each puts on the wire, and which speed sensors they used. Found by GitHub repository search (name, description and readme) and web search; small projects may be missing. Details come from each project's source or README. Nothing here has been tried on our hardware or our watch, and a project's own "works with Garmin" is its author's report.

## 1. Treadmill speed to RSC with the project's own sensor

These do what we want: a sensor on the treadmill, speed over RSC.

- [OpenTread](https://github.com/scottjulian/OpenTread): ESP32 (CYD board), NimBLE-Arduino, GPL-3.0. Taps the treadmill's own reed sensor (section 5) and sends RSC and FTMS together. RSC table: Measurement (notify), Feature `0x0006`, Sensor Location `0` (Other), Device Information, no SC Control Point. No bonding. Cadence 0, total distance sent. The author tested it with a Garmin Forerunner 955.
- [OpenRUNN](https://github.com/lpolasek/OpenRUNN): ESP32-C3, Arduino `BLEDevice` library, MIT. TCRT5000 reflective sensor counting a tape mark on the belt, one pulse per belt loop. RSC table: Measurement (notify, 1 Hz) and Feature `0x0002`, nothing else. Cadence 0. It sends total distance in metres where the unit is decimetres, so do not copy that part. The README names Garmin and Zwift but reports no test.
- [ESP32-treadmill-speed](https://github.com/Alex2504/ESP32-treadmill-speed): ESP32, NimBLE-Arduino 2.x, no licence. TCRT5000 and tape, as above. RSC table: Measurement (notify, 1 Hz), Feature (walking/running status), Sensor Location (top of shoe), Device Information, appearance `0x0440`. Cadence placeholder (default 0), no distance. A `sim` command sends a fixed speed. The README reports a Garmin fenix 8 pairing and showing the simulated pace; the belt sensor is untested.
- [esp-treadmill-sensor](https://github.com/Abasz/esp-treadmill-sensor): ESP32, NimBLE-Arduino, GPL-3.0, with a board profile for the LOLIN C3 mini. Two IR sensors a fixed distance apart; speed is that distance over the transit time, so there is no belt length to calibrate. RSC table: Measurement (4 bytes, 1 Hz), Feature `0x0000`, Sensor Location `0`, SC Control Point, Battery, Device Information. Cadence always 0. No appearance (section 5). No watch test reported.
- [mobilars/RSC](https://github.com/mobilars/RSC): ESP32, Arduino `BLEDevice` library, no licence. Hall sensor on the treadmill's magnet and a sound sensor for steps. Speed is pulses per second times a distance constant. RSC table: Measurement and Sensor Location only, no RSC Feature. The author reports it working on Zwift and Kinomap.
- [FootpodMimic](https://github.com/imwitti/FootpodMimic) ([Hackaday.io](https://hackaday.io/project/167402-make-a-smart-treadmill-for-zwift-running-with-5)): the 2019 project mobilars/RSC is based on. ESP32, reed switch on the existing flywheel magnet, no licence. Same table, no RSC Feature. Zwift works. A commenter reports a Fenix 5X pairs but shows 0.0. The Garmin forum thread [Garmin shows 0.0 speed sent by esp32 over BLE](https://forums.garmin.com/developer/connect-iq/f/discussion/289131/garmin-shows-0-0-speed-sent-by-esp32-over-ble) runs the same code: nRF Connect sees the speed, the watch shows 0.0, and no fix was posted.
- [Add Bluetooth to Treadmill](https://hackaday.io/project/175237-add-bluetooth-to-treadmill): ESP32 and a reed switch on the flywheel magnet, built on FootpodMimic, plus a Wi-Fi page with live stats. 2020, no repository, no licence.
- [BLE-Arduino](https://github.com/Stmf/BLE-Arduino): Arduino with an HM-10 module, set by AT commands to service `0x1814` and characteristic `0x2A53`, plus an FC-03 speed sensor. Minimal, no licence.
- [ESP32-Treadmill-IDF-PlatformIO](https://github.com/arieger2/ESP32-Treadmill-IDF-PlatformIO): ESP32-S3, ESP-IDF NimBLE, MIT (stated in the README). Belt and motor sensors counted in hardware (PCNT, MCPWM capture) and filtered (Kalman), then FTMS and RSC together. Has a simulation mode. Read from the README only, which is in German.
- [csafe-to-ble-esp32-bridge](https://github.com/diegoosorno/csafe-to-ble-esp32-bridge): ESP32, NimBLE-Arduino, no licence. Reads a Life Fitness treadmill over its CSAFE port and sends FTMS and RSC together; the RSC encoder has unit tests. Spanish README.
- [ESP32-C6-pedometer-](https://github.com/M0nteCarl0/ESP32-C6-pedometer-): step counter firmware with RSC (`0x2A53`, `0x2A54`). No licence.
- [STRIDEBRIDGE](https://www.reddit.com/r/esp32/comments/1t071ak/my_esp32_treadmill_smart_sensor_project): ESP32 that takes speed from an optical sensor on an encoder wheel and cadence from an MPU6050 on the running deck, and sends FTMS and RSC. A Reddit post only: no repository or accuracy report was found.
- [pielliptical](https://github.com/smulrine/pielliptical): Raspberry Pi Zero W, Python on BlueZ, accelerometer on an elliptical, RSC to Zwift. GPL-2.0, 2019.

## 2. Treadmill data to RSC bridges

These take speed from a treadmill that already reports it. That is not our speed source, but their RSC code has met real watches.

- [TreadLink](https://github.com/nathanmarlor/treadlink): MIT, ESP32-S3, ESP-IDF NimBLE. `components/ble_rsc_server/ble_rsc_server.c` is 331 lines: Device Information, RSC Measurement, Feature `0x0006`, Sensor Location (top of shoe), appearance `0x0441`, bonding on, total distance in decimetres. Cadence is estimated from speed, 1.4 × km/h + 120 by default. Has a simulated-data mode.
- [RunBridge](https://github.com/RunBridge/RunBridge): closed firmware; the repository holds documentation only. The author tested it with a Garmin Fenix 7 Pro and an Epix 2.
- [thomas-god/treadmill](https://github.com/thomas-god/treadmill): Rust on an nRF52840, MIT. FTMS client and RSC server with a fixed cadence placeholder. RSC table: Measurement, Feature, appearance `0x0440`. Tested with a Garmin Instinct Solar 2 and a Coros APEX Pro 2. Includes desktop emulators for RSC and FTMS (section 5).
- [tread-pod](https://github.com/damszew/tread-pod): Rust on an ESP32-S3 (XIAO), MIT. FTMS client and RSC server; derives speed from distance on treadmills that report only distance, and leaves the treadmill alone when no watch is listening. The README reports correct pace and distance on a Garmin watch with one treadmill.
- [TreadPod](https://github.com/mikhalov/TreadPod): MIT. ESP32 (Arduino, NimBLE-Arduino) or a Windows app; reads a KingSmith treadmill and sends RSC to a COROS PACE 4. RSC table: Measurement with the running flag, Feature `0x0000`. Its notes on how that watch treats cadence are in section 5.
- [walkingpad-ble-footpod](https://github.com/LucasFrendorf/walkingpad-ble-footpod): Python on BlueZ, Linux, GPL-3.0. KingSmith treadmill to RSC; the author tested it on a Garmin Vivoactive 5.
- [NordicFTMS](https://github.com/mikepugh/NordicFTMS): Android app for NordicTrack consoles, GPL-3.0. Sends FTMS and RSC with total distance and a working SC Control Point; cadence 0. Its [RSC notes](https://github.com/mikepugh/NordicFTMS/blob/main/docs/running-speed-and-cadence.md) include a validation checklist. A Garmin epix Gen 2 did not discover it.
- [QZ (qdomyos-zwift)](https://github.com/cagnulein/qdomyos-zwift): GPL-3.0. Its virtual treadmill can advertise RSC ([service](https://github.com/cagnulein/qdomyos-zwift/blob/master/src/virtualdevices/virtualtreadmill.cpp), [measurement encoder](https://github.com/cagnulein/qdomyos-zwift/blob/master/src/characteristics/characteristicnotifier2a53.cpp)), with a Garmin foot-pod mode that changes the cadence (section 5).
- [bomberstudios' gist](https://gist.github.com/bomberstudios/91634258e5c8df49175801336ba23f97): ESP32, Arduino `BLEDevice` library, no licence. FTMS treadmill to RSC in 141 lines: Measurement, Feature `0x0000`, Device Information, fixed cadence 160, a notification every 750 ms. No test report.

## 3. Phone and PC transmitters

- [zwack](https://github.com/paixaop/zwack): Node.js on bleno (macOS, Windows, Raspberry Pi), MIT. Simulates RSC, cycling power and FTMS; keys change speed and cadence while it runs.
- [thomas-god/treadmill](https://github.com/thomas-god/treadmill) ships `utils/bin/rsc_server.rs`, an RSC emulator for the desktop (Linux, macOS, Windows).
- [Transmisor-RSC](https://github.com/Moibe/Transmisor-RSC): Python (bless) on Windows; a slider sets the speed sent to Zwift as RSC. No licence.
- [treadpod-oss](https://github.com/jorted-runner/treadpod-oss): MIT. An iPhone app sends a tapped-in speed to a Raspberry Pi, which broadcasts it as RSC to a COROS watch. Documents what that watch expects from a foot pod.
- [zwift-treadmill-companion](https://github.com/agunawijaya/zwift-treadmill-companion): Android (Kotlin), MIT. The phone as an RSC sensor for Zwift; cadence from a stride length derived from body height.
- [CSC_BLE_Bridge](https://github.com/starryalley/CSC_BLE_Bridge): Android, MIT. ANT+ sensors re-broadcast as BLE cycling, heart rate and RSC.
- [omnibandbridge](https://github.com/omnibandbridge/omnibandbridge): Android. Mi Band and Garmin watch data re-broadcast as RSC over BLE and TCP. No licence.

## 4. Reference implementations

- Nordic nRF Connect SDK: the [peripheral_rscs sample](https://github.com/nrfconnect/sdk-nrf/tree/master/samples/bluetooth/peripheral_rscs) and its [RSC service library](https://github.com/nrfconnect/sdk-nrf/blob/master/subsys/bluetooth/services/rscs.c) implement every feature, including the SC Control Point procedures (set cumulative value, calibration, sensor location). The model for anything optional we add later.
- [omnipython](https://github.com/PyDevices/omnipython): MIT. MicroPython and CircuitPython module `bledev.runningspeed` that serves RSC with a control point; its example was tested on an ESP32-S3 against a PC.
- [SPEED_CELL](https://github.com/polsakov/SPEED_CELL): CC-BY-4.0 protocol notes for the adidas miCoach SPEED_CELL 2, a foot pod made by Garmin's Dynastream. It advertises `0x1814` and serves RSC, Battery, Device Information and a vendor transfer service. Reconstructed from a phone app, not checked against the device.

## 5. What the prior art shows

### GATT table and advertising

- RSC Feature is in every table read for this document that comes with a report of a working Garmin pairing; RunBridge's firmware is closed. The two code lines without it (FootpodMimic, mobilars/RSC) are the ones with "shows 0.0" reports. That fits the spec, which makes Feature mandatory, but nobody has shown that the missing characteristic is the cause.
- Sensor Location and Device Information are in most tables. OpenRUNN has neither and reports no watch test.
- SC Control Point is optional in practice: OpenTread leaves it out and a Forerunner 955 pairs. esp-treadmill-sensor has it and answers "unsupported" to the standard op codes. NordicFTMS implements Set Cumulative Value.
- Appearance, from the Bluetooth SIG [Assigned Numbers](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Assigned_Numbers/out/en/Assigned_Numbers.pdf): `0x0440` Generic Running Walking Sensor, `0x0441` In-Shoe, `0x0442` On-Shoe, `0x0443` On-Hip. Projects that report a Garmin pairing use `0x0440` (ESP32-treadmill-speed, thomas-god/treadmill), `0x0441` (TreadLink) or none (OpenTread). esp-treadmill-sensor commented its `0x0440` out because Garmin stopped discovering the sensor, without naming the watch. The gist uses `0x0341`, which is Heart Rate Belt.
- The advertisement carries `0x1814` as a 16-bit UUID and the name. TreadLink puts the name in the scan response, OpenTread in the main packet. A COROS watch looks the service up by its 16-bit UUID (treadpod-oss).
- Bonding is not required for the watches above: ESP32-treadmill-speed and OpenTread pair with it off. TreadLink allows bonding and keeps the bonds in NVS. The ESP32's fixed address lets a watch reconnect after a restart; on Windows the address changes at every start and the watch must be paired again (TreadPod).
- The 4-byte measurement (flags 0, speed, cadence) carries pace; the watch works out distance itself (ESP32-treadmill-speed). Projects that send distance set flag bit 1 and use decimetres; OpenRUNN and mobilars/RSC send metres. Most projects notify once a second; 250 ms and 750 ms also occur.

### Cadence

- What projects send: 0 (OpenTread, NordicFTMS, esp-treadmill-sensor, ESP32-treadmill-speed by default), a constant (thomas-god/treadmill, the gist: 160), an estimate from speed (TreadLink: 1.4 × km/h + 120; QZ: 150 + 2.5 × km/h when running, 80 + 6 × km/h when walking), or a measured value (mobilars/RSC: sound sensor; TreadPod: the treadmill's step counter).
- COROS PACE 4, measured by the TreadPod author: the watch shows the cadence byte doubled and wraps above 127, so TreadPod sends steps per minute divided by 2. With cadence 0 while the belt runs, the watch ignores the pod's speed and makes up its own.
- Garmin: a comment in the QZ source says a Garmin watch shows the byte doubled (170 sent shows as 340). TreadLink sends 134 for 10 km/h, a sensible steps-per-minute number, which does not fit doubling. The two reports conflict. A Forerunner 955 takes speed from a pod that sends cadence 0 (OpenTread).
- The step 7 test in the plan (send 0, then 255) cannot tell these cases apart. Sending 0, 85 and 170 can: record what the watch shows for cadence each time, and whether pace still follows.

### Speed from pulses

- OpenTread is the only project found that taps the stock sensor, the plan's preferred source. Its notes: the console pulls the reed line up to about 3.2 V and the line drops to 0 V when the reed closes; the ESP32 connects to the sensor line and to sensor ground, with its internal pull-up on the input; the stock console stays connected, and the console's 3.3 V must not be wired to the ESP32. An interrupt handler timestamps every edge and the main loop does the filtering. The stock console kept working.
- OpenTread taps directly, with no optocoupler. The plan calls for one; OpenTread shows the direct tap works when the two boards share ground.
- Timing the gap between pulses is the usual measurement (OpenRUNN, ESP32-treadmill-speed, OpenTread). Counting pulses per second (mobilars/RSC) is coarser. OpenRUNN reports a stop after 1.5 times the last gap, clamped to 750 ms to 5 s. ESP32-treadmill-speed drops an edge that arrives sooner than 80 % of the fastest possible lap, which doubles as its debounce.
- esp-treadmill-sensor needs no belt length: two sensors at a known distance, and speed from the time a mark takes to pass both.

### Test tools

- A PC or phone can play the foot pod before our firmware exists: zwack (keys set speed and cadence), the `rsc_server` desktop emulator from thomas-god/treadmill, or the Transmisor-RSC slider. With zwack the watch's cadence behaviour can be measured early.
- Firmware simulation modes: TreadLink, ESP32-treadmill-speed (`sim`), ESP32-Treadmill-IDF-PlatformIO, csafe-to-ble-esp32-bridge (`sim on`).

## 6. Candidates to adapt

- ESP-IDF with NimBLE: TreadLink's `ble_rsc_server` (MIT). Complete table with a Garmin test behind it, plus bonding. Feed it speed from the sensor instead of from FTMS.
- Arduino with NimBLE-Arduino: TreadPod's firmware (MIT). OpenTread's `hw_ble_rsc.cpp` is the shortest table with a Garmin test behind it, but it is GPL-3.0 and can serve as a reference only.
- mobilars/RSC and FootpodMimic, the candidates named in the plan, are a poor base: no RSC Feature, the Bluedroid `BLEDevice` library, no licence.
- OpenRUNN is MIT and runs on the ESP32-C3, but uses the Bluedroid `BLEDevice` library, sends neither Sensor Location nor Device Information, and gets the distance unit wrong.

## 7. Sensors the projects used

Read in each project's README, hardware notes or source on 2026-12-14. The outcome lines are the authors' reports.

### Hall sensors

- mobilars/RSC: a hall board it calls "TW-492", powered from the ESP32's 3.3 V, output on pin 26, rising-edge interrupt. Its [video](https://www.youtube.com/watch?v=-dS94BYqaKo) shows a small three-pin board on a red PCB held against the front roller, where the treadmill's own magnet passes. "TW-492" matches no chip or module name that could be found, so the sensor itself is unknown. The author reports it working on Zwift and Kinomap.
- [Antanaitis' build](https://antanaitis.lt/2022/08/28/introducing-bluetooth-for-your-treadmill-with-an-esp32-board) (not otherwise in this list; it runs the "Add Bluetooth to Treadmill" sketch): a bare A3144 hall switch, glued next to the treadmill's stock sensor so both see the same magnet. The author reports it working on Zwift after much adjustment of the position; a reader's copy never produced a reading. The A3144 is specified for 4.5 V to 24 V ([datasheet](https://www.allegromicro.com/-/media/files/datasheets/a3141-2-3-4-datasheet.pdf)), so it needs a 5 V supply. Its open-collector output is safe for a 3.3 V input when pulled up to 3.3 V.
- ESP32-Treadmill-IDF-PlatformIO names no part: "hall sensor or optical sensor".

No other project in the list used a hall sensor.

### Optical sensors

- OpenRUNN, ESP32-treadmill-speed and esp-treadmill-sensor all use a TCRT5000 module: an infrared LED and a phototransistor that face the belt, with an LM393 comparator and a trimmer that sets the switching point. It comes as the three-pin KY-033 (GND, V+, S) and as a four-pin board with an added analog output. All three feed it from 3.3 V. OpenRUNN and esp-treadmill-sensor enable the ESP32's internal pull-up and trigger on the falling edge. A light mark on the dark belt (tape or chalk) gives one pulse per belt loop.
- Mounting distance: 2 mm to 10 mm above the belt (ESP32-treadmill-speed) or 1 cm to 2 cm (esp-treadmill-sensor). The sensor chip itself has its peak response at 2.5 mm and a useful range of 0.2 mm to 15 mm ([datasheet](https://www.vishay.com/docs/83760/tcrt5000.pdf)).
- The output polarity differs between boards. The KY-033 is usually LOW over a light surface ([ArduinoModules](https://arduinomodules.info/ky-033-line-tracking-sensor-module)), which is what ESP32-treadmill-speed saw.
- lefty01/ESP32_TTGO_FTMS (an FTMS project) offers two "IR obstacle avoidance sensor" modules about 100 mm apart with marks on the belt, as an alternative to its reed switch.
- FootpodMimic began with an "LM393 speed sensor" clamped to the treadmill and gave it up as unsustainable.
- BLE-Arduino names an FC-03, a slotted optocoupler (ITR9608) with an LM393 comparator, or an LED and a photoresistor.
- NPE Runn (commercial) is also optical; see RESEARCH.md.

### Reed switches and taps

- FootpodMimic: a reed switch bought on eBay, held against the existing flywheel magnet. It needed debouncing.
- "Add Bluetooth to Treadmill": the "Universal 2Pin Treadmill Speed Sensor" from AliExpress ([item 4000023371194](https://de.aliexpress.com/item/4000023371194.html)), a replacement treadmill reed switch. One wire to ground, the other to pin 26 with the internal pull-up, falling-edge interrupt.
- lefty01/ESP32_TTGO_FTMS: the same reed switch mounted next to the stock reed contact, with an external pull-up. On a treadmill with an MC2100ELS-18w motor controller it also reads the controller's 5 V tach wire through a 5 V to 3.3 V level shifter.
- OpenTread taps the stock reed sensor (section 5).

### Reed switch and hall sensor compared

A reed switch is a switch operated by a magnet: a glass tube holding two metal blades that touch when a magnet comes near and spring apart when it leaves. It has two wires, needs no power and has no polarity. In a treadmill a magnet on a roller passes it once per revolution, and each pass is one pulse ([SparkFun guide](https://learn.sparkfun.com/tutorials/reed-switch-hookup-guide)).

| | Reed switch | Hall switch (A3144) |
|---|---|---|
| Wires | 2 | 3: supply, ground, output |
| Supply | None | 4.5 V to 24 V, so 5 V |
| Output | A contact that closes | Open collector, pulled low by the sensor |
| Magnet | Either pole | South pole facing the marked side |
| Wear and bounce | Mechanical; the contacts bounce for a millisecond or two | Solid state; no bounce |
| Handling | The glass tube breaks if the leads are bent close to it | Robust |

Wiring a reed switch to the ESP32 takes two connections: one wire to ground and the other to a GPIO with the internal pull-up enabled. The pin reads high and goes low while the magnet is near. A hall switch runs from 5 V with its output pulled up to 3.3 V, unless it is a type rated for 3.3 V.

Which one a treadmill has can be told with a multimeter: two wires and a resistance that changes when a magnet passes by hand means a reed switch; three wires and a supply voltage mean a hall sensor.

### Quirks the projects ran into

Reed and hall switches:

- Bounce. FootpodMimic reports that its reed switch needed debouncing. The "Add Bluetooth to Treadmill" sketch ignores edges for a while after each hit. OpenTread accepts a closure only after the line has been open for 5 ms and refuses a second pulse within 20 ms of the last one (`src/core/config.h`).
- Low-speed resolution. One magnet gives one pulse per roller revolution. lefty01's oscilloscope table shows 900 ms between pulses at 1 km/h and 1840 ms at 0.5 km/h, against 40.8 ms at 22 km/h. Near walking speed the speed reading can change only about once a second. ESP32-Treadmill-IDF-PlatformIO also counts at the motor, where the pulse rate is higher.
- Placement. Antanaitis had to move the A3144 around before it gave stable readings, and found it skipped pulses sometimes; a reader's copy gave no reading at all. DudaLuk's build ([lukasz_esp32](https://github.com/DudaLuk/lukasz_esp32), FTMS) mounts the same sensor 2 mm to 5 mm from the magnet and runs it from 3.3 V, below its 4.5 V minimum, with a 10 kΩ pull-up and 100 nF to ground on the output.
- Polarity. The A3144 switches when the south pole faces its marked side; a magnet turned the other way does nothing (datasheet).
- A tap can disturb the console. OpenTread: with ground and signal swapped the ESP32 still counts pulses, but the stock console stops seeing the belt; the console's 3.3 V must not be wired to the ESP32; without the console the line has no pull-up, so a 10 kΩ resistor to 3.3 V is needed.
- The console's speed can be wrong. OpenTread's stock console shows about 14 % more distance than the belt travels, so it counts pulses against a measured distance per pulse instead of trusting the console. In the Runn review, DC Rainmaker's treadmill wobbled by a few km/h at higher speeds.
- Pin choice. lefty01 moved its reed input from GPIO36 to GPIO26 after interrupt trouble ([ESP-IDF issue 4585](https://github.com/espressif/esp-idf/issues/4585)).

Optical sensors:

- Supply voltage. OpenRUNN powers the TCRT5000 module from 3.3 V because at 5 V its output is too high for the ESP32-C3 input.
- Threshold. The trimmer decides what counts as a reflection. OpenRUNN sets it until the output changes once per marker; ESP32-treadmill-speed until the LED is off over the belt and on over the tape.
- Chatter. ESP32-treadmill-speed found that the comparator chatters at each edge of the tape. It ignores any edge within 80 % of the shortest possible lap, and never less than 50 ms.
- Height above the belt. esp-treadmill-sensor: too close saturates the detector and passages get missed, too far and nothing triggers, and the trimmer cannot fix a wrong height. It mounts 1 cm to 2 cm above the belt; ESP32-treadmill-speed uses 2 mm to 10 mm.
- Module orientation. esp-treadmill-sensor had to desolder the sensor from its board and solder it on the other side.
- Marks come off. The reflective stickers of DC Rainmaker's Runn flew off a textured belt within a few belt turns. Correction fluid worked, and esp-treadmill-sensor suggests a chalk pen.
- Interference. A [Raspberry Pi treadmill conversion](https://membarrier.wordpress.com/2023/01/25/raspberry-pi-powered-treadmill) found its infrared belt speedometer fine for testing and unreliable once someone ran on the machine, which it puts down to electrical interference. One report, cause unconfirmed.
- Position on the deck. NPE's FAQ [says](https://support.npe.fit/hc/en-us/articles/360037484811-Runn-FAQs) speed spikes are a reason to move the Runn 10 cm to 15 cm away from the end of the treadmill.

When to report a stop differs: OpenRUNN after 1.5 times the last gap (750 ms to 5 s), OpenTread after 2.5 s, ESP32-treadmill-speed after 3 s, esp-treadmill-sensor after 5 s.

### Accelerometer for cadence

No project in this list reports working cadence from an accelerometer on a treadmill and has a repository behind it.

- STRIDEBRIDGE (section 1) measures cadence with an MPU6050 "attached directly to the running deck". The post gives no accuracy figures.
- NPE Runn (commercial) measures cadence from the vibration of footsteps through the deck, with accelerometers ([NPE FAQ](https://support.npe.fit/hc/en-us/articles/360037484811-Runn-FAQs), [DC Rainmaker](https://www.dcrainmaker.com/2020/01/treadmill-sensor-everything.html)). NPE's caveats: a heavily cushioned deck softens the vibration, so cadence can be missing or low, and moving the sensor helps; for walking, cadence "may not be reliable" because treadmill stiffness varies.
- [pielliptical](https://github.com/smulrine/pielliptical) reads an ADXL345 on an elliptical footrest. It treats each change of direction of the x-axis as a step, computes cadence as 60 000 divided by the time between steps, and reports a stop after 20 quiet reads or 2 s. Its speed is a guess from cadence and peak acceleration.
- mobilars/RSC uses a sound sensor instead: footsteps trigger it, edges closer than 200 ms are ignored, and cadence goes to 0 after 2 s without a step. The author says it is not properly tested.
- Planned, not built: esp-treadmill-sensor (accelerometer for foot-strike cadence on its backlog), eborchardt/BluetoothTreadmill (piezo sensor or microphone in its TODO), "Add Bluetooth to Treadmill" (accurate cadence as a future objective).
- From the treadmill's own step counter: TreadPod and walkingpad-ble-footpod. TreadPod's treadmill sometimes stalls its counter (section 5).
- Worn on the foot instead of mounted on the treadmill: a [2026 paper](https://e-journal.politanisamarinda.ac.id/index.php/tepian/article/download/3977/1206/17249) on an ESP32 and LSM6DS3 foot pod with RSC output, whose Bluetooth part was tested with dummy data only; [wearable-my-foot](https://github.com/fuzzylabs/wearable-my-foot), an Arduino IMU pod that tries cadence by peak detection, FFT and autocorrelation, none of which matched Stryd or Garmin in its table.
- The MPU6050 in lefty01's project measures incline, not cadence.

### What this says for us

- The treadmill's own magnet is the route with the most working reports: a reed or hall switch beside it, or a tap on the stock sensor. FootpodMimic dropped its optical sensor for it.
- The TCRT5000 route needs no magnet, and with two sensors no belt length, but none of the three optical builds reports a test with real belt data and a watch. ESP32-treadmill-speed states that its belt sensor is untested.
- Another Zipro treadmill, the Tekno, lists a speed sensor (part 60, "Sensor 400") and a magnetic ring (part 61) in its [manual](http://www.zipro.pl/cms/manuals/TEKNO.pdf). The Jogger manual lists neither. If the Jogger shares the design, its sensor reads a magnetic ring on a roller.
- For cadence from foot strikes, the only prior art is one DIY post with an MPU6050 on the deck and the commercial Runn. Zipro lists shock absorbers in the Jogger's cushioning ([product page](https://www.zipro.pl/produkty/bieznie/jogger)), and a cushioned deck is where the Runn's cadence reading gets weak.
