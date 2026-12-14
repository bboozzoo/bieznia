# Accelerometer for cadence: options and wiring

Desk research from 2026-12-14. The plan's future goal is measured cadence in the RSC cadence field, from foot strikes picked up through the deck (PLAN.md, section 80). No project in PRIOR-ART.md reports working cadence from a treadmill-mounted accelerometer with a repository behind it; the two references are STRIDEBRIDGE (MPU6050 on the deck, no figures) and the commercial NPE Runn. This document lists the popular chips, what the deck signal looks like, and how to wire the 1.5 m from the console to the deck.

## 1. What the prior art does with the accelerometer

- NPE Runn: one three-axis accelerometer serves both incline and cadence, detecting foot strikes as vibrations through the belt and deck ([Road Trail Run review](https://www.roadtrailrun.com/2020/01/north-pole-engineering-runn-review.html)). It mounts at the side of the treadmill on a rail. The [NPE FAQ](https://support.npe.fit/hc/en-us/articles/360037484811-Runn-FAQs) says a heavily cushioned deck can soften the vibration so cadence is missing or low, and recommends moving the sensor toward the front, near the motor housing, where the frame is stiffer. For walking, cadence "may not be reliable" because treadmill stiffness varies.
- [VibRun](https://par.nsf.gov/servlets/purl/10638820) (academic, 2023): an IMU attached to the side of the treadmill captures foot-strike vibrations, from which a model estimates step count, foot strikes and more. Confirms the signal is usable from a non-rotating frame point.
- STRIDEBRIDGE (PRIOR-ART.md section 1): MPU6050 "attached directly to the running deck", no accuracy report.
- [pielliptical](https://github.com/smulrine/pielliptical): ADXL345 on an elliptical footrest; each direction change of one axis is a step. Not a treadmill, but a simple algorithm that worked for that machine.
- [wearable-my-foot](https://github.com/fuzzylabs/wearable-my-foot): foot-worn IMU, tried peak detection, FFT and autocorrelation for cadence; none matched Stryd or Garmin. A warning that cadence algorithms are the hard part.

## 2. Popular accelerometer choices

The usual candidates in the hobby market, with the numbers from datasheets and comparison write-ups:

| Chip | Common module | Interface | Max accel ODR | Noise density | Hardware tap/interrupt | Notes |
|---|---|---|---|---|---|---|
| MPU-6050 | GY-521 (~10 zł) | I2C only | 1 kHz | ~400 µg/√Hz | no (software only) | Oldest and cheapest, most tutorials. [EOL notice PCN-000614](https://invensense.tdk.com/wp-content/uploads/2023/09/PCN-000614.pdf): discontinued, last-time-ship 2024-12-31. [Fakes are common](https://forum.arduino.cc/t/mpu-6050-a-module-problems-who-am-i-reports-0x98-not-0x68-as-it-should-fake-mpu-6050/861956) and it is "outdated and noisy" |
| LIS3DH | Adafruit or generic boards | I2C + SPI | 1.34 kHz (12-bit), 5.3 kHz (low-power) | ~220 µg/√Hz | yes (single/double tap) | Low power, well-supported (Adafruit LIS3DH) |
| ADXL345 | GY-291 | I2C + SPI (module usually I2C only) | 3.2 kHz | ~290 µg/√Hz (X/Y) | yes (tap, activity, free-fall with thresholds) | Battle-tested, 10-bit, hardware impact interrupts |
| LSM6DS3 / LSM6DS3TR-C | GY-LSM6DS3 (~$1.7 on AliExpress) | I2C + SPI | 6.7 kHz | ~90 µg/√Hz at ±2/4 g | yes (tap, pedometer, embedded FSM) | Modern ST phone-generation part, 8 kB FIFO, newest of the cheap boards. [Clones exist](https://www.aliexpress.com/i/1005007136051450.html): a buyer reports a WHO_AM_I mismatch on a clone, code must not depend on it |
| ICM-42670 / ICM-42688 / LSM6DSV | Adafruit-grade boards | I2C + SPI | 6.7-32 kHz | better still | yes | Better noise and features, pricier modules, less tutorial coverage |
| ADXL355 | evaluation boards | SPI | 4 kHz | 22.5 µg/√Hz | no | Seismic-grade, ~$20-40. Overkill here |

(Sources: [comparison report](https://interreg-danube.eu/storage/media/01KN1F4GMAXV26R4PR0J2ZKV4S.pdf) for sensitivity/ODR/noise tables, [noise numbers per part](https://www.xmagelec.com/blog/mpu6050-vs-adxl345-vs-lsm6ds3-motion-sensor-replacement), [GeoShake overview](https://geoshake.org/blog/top-accelerometers-diy-earthquake), [head-to-head of the three classics](https://zbotic.in/accelerometer-buying-guide-india-adxl345-vs-mpu6050-vs-lis3dh).)

What matters for our use, in order:

1. Sampling rate. A foot strike is a short transient; gait studies sample the tibia at 1000-1667 Hz (survey in [this comparison](https://pmc.ncbi.nlm.nih.gov/articles/PMC10255839)), and the deck signal carries content into the hundreds of Hz. 1 kHz is a comfortable target; all candidates except the ±10-bit MPU-6050 in low-power modes can do 1 kHz or more.
2. Noise is second. We are detecting events at ~2-3.3 Hz impact rate against a broadband background, not measuring tiny DC tilts, so even the MPU-6050's noise is likely tolerable. The LSM6DS3 is three to four times quieter for the same money.
3. SPI on the chip is a hidden advantage: it gives a way out if a long cable defeats I2C (section 4). The MPU-6050 has no SPI, which is the strongest argument against it here despite the price.
4. Hardware tap/interrupt detection (ADXL345, LIS3DH, LSM6DS3) opens a trick: the sensor itself thresholds the impact and pulses an INT line. The MCU then only has to count pulses, which makes a long cable almost trivial - one wire instead of a data bus. Untested for foot strikes; tap thresholds are usually tuned for finger taps, and deck impacts may be several g. Worth trying before any bus-extender hardware.
5. Range: use ±16 g (or at least ±8 g). Impact spikes can clip a ±2 g range. Clipping an event still counts as an event, but headroom is free.

Cadence is periodic at the step rate (walking ~100-130, running ~150-200 steps/min), so the detection problem is: band-pass the signal roughly 5-100 Hz, threshold peaks, impose a refractory gap of ~200-250 ms, count. Fancier options (FFT, autocorrelation) exist but wearable-my-foot shows they are not automatically better. Validate against the watch's own wrist cadence or a video.

## 3. The 1.5 m problem

I2C was designed for traces and short jumpers, not for a 1.5 m run across a treadmill. The rule of thumb from the [i2c.net length guide](https://i2c.net/blog/i2c-cable-length) and [NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf):

- Up to ~1 m: just works at 100-400 kHz.
- 1-2 m: possible at 100 kHz with strong pull-ups (1.8-2.2 kΩ), twisted pairs, and sane routing - the user's 1.5 m sits at the ragged edge.
- The treadmill adds what the guide calls the worst case: a brushed DC motor, which is a documented I2C noise source ([EMI discussion](https://industrialmonitordirect.com/blogs/knowledge-base/fixing-i2c-emi-noise-from-brushed-dc-motor-sources/)).

Options, cheapest first:

1. **Shorten the run - the best option.** The console cable's lower end is at the controller under the motor hood, which is a plastic case close to the front of the deck. Put the ESP32 there: the deck-mounted sensor is then well under 0.5 m away, I2C is safe at 100-400 kHz, and the console tap is a slow pulse line that does not care about 1.5 m. Bonus: the NPE FAQ explicitly says the stiffer frame near the motor housing gives the best cadence signal, so the sensor belongs at the front of the deck anyway - the same corner the hood is at. Check that BLE reaches the watch from inside the hood (it is plastic; verify on the bench).
2. **Tap-detection interrupt line only.** With ADXL345 / LIS3DH / LSM6DS3, stream nothing: run VCC, GND, and INT over whatever distance and count INT pulses. Robust to noise, but thresholds need tuning and per-step double triggers are a risk.
3. **SPI instead of I2C.** LIS3DH, ADXL345 and LSM6DS3 all have SPI on the chip. Over 1.5 m, keep the clock at ~1 MHz or less, use twisted pairs each with a ground (SCK+GND, MOSI+GND, MISO+GND, CS), and it works; this is a known technique ([stackexchange](https://electronics.stackexchange.com/questions/480648/best-method-to-drive-spi-over-1-m)). Cost: 4-5 wires instead of 2, and the cheap MPU-6050 module drops out of contention.
4. **I2C bus extender.** P82B715 buffer pair (rated to ~50 m of twisted pair, [module](https://sandboxelectronics.com/?product=active-i2c-long-cable-extender-p82b715)) or differential PCA9615 (SparkFun QwiicBus kit). Adds two small boards. This is the fix when the ESP32 must stay at the console.
5. **Keep I2C bare at 100 kHz, 2.2 kΩ pull-ups, twisted pair.** Cheapest to try since it is free, but do not count on it next to the motor.

Never mount the sensor on anything that rotates; deck, rail or fixed frame only.

## 4. The Jogger's console arms (JOGGER.pdf)

The Jogger's console is not bolted to a solid upright: it rides on two folding columns, and the vibration question has to include them.

From the assembly diagram (JOGGER.pdf page 2) and the parts list (EN section, p. 16):

- Main frame (1); treadmill column left/right (2 L/R); panel frame (3) carries the console housing (upper panel cover 12, lower 13), the shelf (4) and the handrail holders (14/15) with the handrail pulse sensors (32/33).
- Each column meets the main frame at a folding hinge, clamped by a hand knob: column knob (22), qty 2, with screw M8×25 (47), flat washer Φ10.5×Φ20×2.0 (60) and washer (55). The folding instructions (p. 6) confirm: "Unscrew both column folding knobs ... to loosen the hinge. Fold the columns flat along the running belt."
- The columns are slim tubes with the console mass on top, and the deck rests on the main frame through shock absorbers (27 ×4, 28 ×2).

What this geometry suggests:

- The console end of each arm is a cantilever: slim tube + friction-clamped hinge + top mass is a classic resonant system. Foot impacts excite the main frame directly - the deck-to-frame path runs through the shock absorbers, so the frame vibration bypasses the deck cushioning that weakens the Runn's cadence signal. A cantilever can amplify motion near its own resonance, which is why the console visibly shakes while running. Expect the horizontal/rocking components to be amplified most.
- This is a hypothesis, not a measurement: the arms could equally show mostly their own ringing, loosely coupled to the step rate. The test in section 6 decides.
- If the signal at the console is good, the whole 1.5 m problem disappears: sensor and ESP32 live in the console housing with centimetres of I2C, and the speed-signal tap is local too - the console end of the bottom wire (61) is where OpenTread-style tapping starts.
- Caveats: a loose knob turns the joint into a rattle (the manual says to re-check bolt tightness monthly); hands on the handrails inject noise; the columns fold flat along the belt, so a console-mounted device must tolerate folding - the stock bottom wire already passes through the hinge and survives it, which is a proven route for our wires too.

Mounting-point comparison, given the drawings:

| Point | Coupling to foot strikes | Wiring | Risks |
|---|---|---|---|
| Console housing (12/13, on the panel frame 3) | Through two clamped cantilever arms, possibly amplified | All local: ESP32 + sensor + tap in one box | Resonance/ringing, handrail noise, folding, loose knobs |
| Deck front edge, near the motor hood | Direct, through the cushioned deck; stiffer near the front (NPE FAQ) | I2C well under 0.5 m if ESP32 sits in the hood | Signal softened by cushioning; hole or clip through the hood lip |
| Deck mid / side rail | Direct, but softest part of the deck | Needs the hood run or a long bus | Weakest signal per the Runn experience |

## 5. On the suggested wiring

The suggestion (MPU6050 or LIS3DH, SDA GPIO5, SCL GPIO6, rigid on deck, short I2C wires, ESP32 near the sensor, tap the console cable low) is consistent with all of the above:

- GPIO5/GPIO6 on the ESP32-C3 are fine I2C pins. The strapping pins to leave alone at boot are GPIO2, GPIO8 and GPIO9. Set the pins explicitly with `Wire.begin(SDA, SCL)` rather than trusting the variant's defaults.
- "ESP32 near the sensor" is the right call. Section 4 gives two places that satisfy it: the motor hood (short I2C to the deck plus a local console-tap end) and, if the arms carry the signal well, the console housing itself, where nothing is more than centimetres away. The console location is the one that removes the bus question entirely.
- MPU6050 as the first part is defensible purely on price (~10 zł and every library exists), but with the last-time-ship date passed the GY-521 stream is clones of varying quality. If buying one part, the LSM6DS3 board at a similar price is newer, quieter, faster, has SPI, and has an embedded pedometer/FSM to experiment with.

## 6. What this says for us

- The signal is real: a commercial product (Runn) and an academic system (VibRun) both derive cadence from deck/side vibration. The Jogger's cushioned deck is the known risk; the front of the deck near the motor housing is where NPE says the signal is best.
- The Jogger's console arms (section 4) add a second candidate the prior art does not cover: the two hand-knob-clamped columns may deliver an amplified signal at the console, and a console mount needs no long bus at all.
- Buy one cheap module to test the signal before committing: an LSM6DS3 board (preferred) or a GY-521 MPU6050 (cheapest). Bench test: tape it to the front of the deck, log samples over serial while walking and running, and check that foot strikes stand out above the belt/motor background.
- Compare at least two mounts with the same sensor in one session: front deck edge and console housing (section 4 table). The winner decides where the ESP32 lives.
- Keep SPI as the fallback if I2C misbehaves, and the tap-interrupt line as a possible simplification. Both need LSM6DS3/LIS3DH/ADXL345, not the MPU6050.
