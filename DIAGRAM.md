# Diagram: the whole concept

One schematic for the whole idea: the treadmill's belt speed gets tapped, timed by the ESP32-C3, and broadcast as an RSC foot pod that a Garmin watch or Zwift pairs with. Findings behind each block: [PLAN.md](PLAN.md), [RESEARCH.md](RESEARCH.md), [PRIOR-ART.md](PRIOR-ART.md), [ACCELEROMETER.md](ACCELEROMETER.md).

## Signal chain: belt to watch

Solid = v1 scope. Dashed = fallback or future goal.

```mermaid
flowchart LR
    subgraph TREADMILL["Zipro Jogger treadmill"]
        BELT["Belt turns the front roller<br/>(roller carries a magnet<br/>or magnetic ring)"]
        SENSOR["Stock speed sensor<br/>(reed, 2 wires,<br/>near the front roller)"]
        CONSOLE["Stock console"]
        CTRL["Motor controller<br/>(PCB-ZYXK9 style board)"]
        BELT -- "1 pulse per magnet pass" --> SENSOR
        CONSOLE --- CTRL
    end

    subgraph TAPBOX["Isolation"]
        OPTO["Optocoupler<br/>(shares no ground<br/>with the controller)"]
    end

    subgraph ESP["ESP32-C3 mini (BLE 5)"]
        GPIO["GPIO interrupt<br/>(debounce: 5 ms open,<br/>20 ms between pulses)"]
        CALC["Speed computation<br/>speed = distance per pulse<br/>/ time between pulses,<br/>smoothed, 0 on timeout"]
        BLE["BLE peripheral<br/>(NimBLE / Arduino)"]
        GPIO --> CALC --> BLE
    end

    subgraph GATT["RSC service 0x1814"]
        MEAS["RSC Measurement 0x2A53<br/>(notify, ~1 Hz)<br/>speed uint16, 1/256 m/s<br/>cadence uint8"]
        FEAT["RSC Feature 0x2A54<br/>(read, mandatory)"]
    end

    SENSOR -- "reed line:<br/>~3.2 V idle, 0 V when closed" --> OPTO
    OPTO -- "isolated pulse" --> GPIO
    BLE --- GATT

    GARMIN["Garmin watch<br/>pairs as a foot pod:<br/>indoor pace and distance"]
    ZWIFT["Zwift<br/>(accepts foot pods<br/>and FTMS treadmills)"]
    MEAS --> GARMIN
    MEAS --> ZWIFT

    TEST["Bench test first:<br/>nRF Connect for the GATT table,<br/>zwack or rsc_server emulator<br/>as a stand-in foot pod"]
    TEST -.-> GARMIN

    HALL["Fallback sensor:<br/>hall switch + magnet<br/>on the front roller<br/>(A3144 needs 5 V)"]
    HALL -.-> GPIO

    ACCEL["Future: accelerometer<br/>on the deck<br/>(foot-strike cadence)"]
    ACCEL -. "measured cadence" .-> CALC

    FTMS["Future: FTMS 0x1826<br/>next to RSC"]
    FTMS -. "speed data" .-> ZWIFT
    ZWIFT -. "speed control" .-> FTMS
```

Why RSC and not FTMS alone: a Garmin watch pairs an RSC sensor natively as a foot pod and ignores the speed of an FTMS treadmill; Zwift accepts both ([RESEARCH.md](RESEARCH.md), sections 1-2).

## Firmware data flow

```mermaid
flowchart LR
    ISR["GPIO ISR<br/>on pulse edge"] --> DEB["Debounce<br/>and timestamp"]
    DEB --> INT["Pulse interval"]
    INT --> SPD["Speed task:<br/>distance per pulse<br/>/ interval,<br/>smoothed window,<br/>timeout reports 0"]
    SPD --> ENC["Encode RSC Measurement:<br/>flags + speed x256 m/s<br/>+ cadence byte"]
    ENC --> NIMBLE["NimBLE GATT server:<br/>notify ~1 Hz"]
    NIMBLE --> ADV["Advertise as<br/>Generic Running Walking Sensor<br/>(appearance 0x0440,<br/>drop it if the watch<br/>stops discovering us)"]

    CAD["Cadence byte:<br/>0 vs estimate vs measured<br/>(step 7 test on the watch<br/>decides what to send)"]
    CAD --> ENC
```

The measurement is 4 bytes in v1 (flags, speed, cadence); the watch derives distance itself. Cadence is mandatory in every notification but a treadmill has none, so what goes in the byte is a step 7 experiment, not a design decision ([RESEARCH.md](RESEARCH.md), section 3).

## Open decisions the investigation settles

```mermaid
flowchart TD
    LOOK["Physical inspection:<br/>open console and motor hood,<br/>photo every board"] --> FOUND{"Speed sensor found?"}
    FOUND -- "2 wires: reed" --> REED["Measure with a magnet:<br/>open/closed toggle,<br/>bounce is normal"]
    FOUND -- "3 wires: hall or optical" --> HALL3["Measure supply<br/>(expect 5 V)<br/>and output"]
    FOUND -- "none visible" --> UART["Look for unpopulated<br/>Bluetooth module pads on the<br/>console PCB (FitShow UART,<br/>4800 baud on other models)"]
    REED --> GND{"Sensor ground =<br/>console ground?"}
    HALL3 --> GND
    GND -- "yes" --> DIRECT["Optocoupler in series<br/>(OpenTread taps directly,<br/>no optocoupler)"]
    GND -- "no / unsure" --> ISO["Optocoupler for isolation"]
    DIRECT --> CAPTURE["Logic analyzer:<br/>belt off, turn by hand,<br/>record Hz at each speed setting"]
    ISO --> CAPTURE
    CAPTURE --> TABLE["Speed-to-Hz calibration table<br/>(console display overstates<br/>distance by ~14 %:<br/>trust the table, not the console)"]
    TABLE --> WIRE["Wire it up and<br/>calibrate the firmware"]
```
