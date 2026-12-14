# bieznia

Turning a Zipro Jogger treadmill into a smart treadmill: BLE RSC (foot pod) speed (and later cadence) for Garmin watches and Zwift.

Hardware on hand: ESP32-C3 mini, optocouplers, Saleae-compatible logic analyzer, multimeter, soldering station, hot glue.

## Index

- [PLAN.md](PLAN.md) - goal, investigation steps, firmware and BLE notes, future goals.
- [RESEARCH.md](RESEARCH.md) - findings on BLE profiles, Garmin, Zwift and other treadmills, with sources.
- [PRIOR-ART.md](PRIOR-ART.md) - projects that broadcast RSC: what they put on the wire, the speed sensors they used, what to reuse.
- [ACCELEROMETER.md](ACCELEROMETER.md) - accelerometer options for cadence: chips, the deck signal, and wiring across the 1.5 m to the deck.
- [DIAGRAM.md](DIAGRAM.md) - mermaid schematics: the whole signal chain, the firmware data flow, and the open decisions.
- [JOGGER.pdf](JOGGER.pdf) - treadmill user manual (parts list, exploded views, computer manual).

Add a line here for every new document or folder.
