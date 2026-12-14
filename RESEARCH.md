# Research: BLE profiles for treadmill speed

Desk research from 2026-12-14. Each note says how sure it is: read in the source, reported by users, or not tested. Nothing here has been tried on our hardware or our watch yet.

## 1. Garmin Forerunner: RSC works, FTMS does not

- RSC (Running Speed and Cadence service, 0x1814) is what the watch pairs natively. It shows up as a foot pod and supplies pace and distance indoors. Read in the manuals:
  - Forerunner 265: the sensor types include Foot Pod and Smart Trainer. There is no treadmill type. ([manual](https://www8.garmin.com/manuals-apac/webhelp/forerunner265series/EN-SG/GUID-1EB163AD-E2DB-4E52-A1E1-ED6D4A8B3D61-7598.html))
  - Forerunner 745 and 945: "You can run indoors using a foot pod to record pace, distance, and cadence." ([745](https://www8.garmin.com/manuals/webhelp/GUID-2492EDA1-1182-400B-8F43-D8B3211E4F3C/EN-US/Forerunner_745_OM_EN-US.pdf), [945](https://www8.garmin.com/manuals/webhelp/forerunner945/EN-US/Forerunner_945M_OM_EN-US.pdf))
  - The foot pod settings cover Speed and Distance (Indoor or Always). There is no cadence setting. ([Forerunner 245](https://www8.garmin.com/manuals/webhelp/forerunner245/EN-US/GUID-ECD3DF02-17CF-48E7-9B93-FCED901BBB22.html))
- FTMS (Fitness Machine service, 0x1826) does not feed the watch's pace or distance.
  - A fenix 8 Pro owner reports that the watch pairs an FTMS treadmill as a "Trainer", but the Treadmill activity keeps estimating speed and distance from the wrist. Garmin staff answered by asking for a feature request. ([Garmin forum, 2026](https://forums.garmin.com/outdoor-recreation/outdoor-recreation/f/fenix-8-series/441206/support-bluetooth-ftms-treadmill-speed-and-distance-in-treadmill-run-activities))
  - Third-party Connect IQ data fields can read an FTMS treadmill and log its speed as extra fields. They cannot replace the watch's own pace and distance. ([garmin-treadmill-ftms-field](https://github.com/mladimatija/garmin-treadmill-ftms-field), [FTMS Datafields](https://absolutebollockscreations.com/apps/ftms/))
  - Some web guides describe a direct FTMS pairing ([example](https://www.acciyo.com/treadmills-that-connect-to-garmin-your-ultimate-guide-for-seamless-indoor-runs)). They show no test and conflict with the sources above, so they are not trusted here.
- Bluetooth sensors work only on the Music versions of the Forerunner 165 and 255, says the note in their manuals. ([Forerunner 165](https://www8.garmin.com/manuals-apac/webhelp/forerunner165series/EN-SG/GUID-3FE02F8C-CD4E-4F31-8D01-A094DA444826-1551.html), [Forerunner 255](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/Forerunner_255_OM_EN-US.pdf))

## 2. Zwift accepts both

- Zwift takes run speed from FTMS treadmills and from Bluetooth foot pods. ([Zwift: Compatible Running Hardware](https://support.zwift.com/en_us/compatible-running-hardware-SycvahzDB))
- Zwift's list names specific foot pods (Zwift RunPod, Stryd, Polar Stride) and says many other Bluetooth devices may work. Not tested: whether our own RSC device appears as a foot pod. One app developer reports that a standard RSC broadcast shows up in Zwift as a normal foot pod. ([Zwift forum, 2026](https://forums.zwift.com/t/stride-sensor/669280))
- The only treadmill Zwift controls is the Wahoo KICKR RUN. ([Zwift: Connecting your devices](https://zwift.helpjuice.com/gearing-up-for-your-first-run/connecting-your-devices-for-running))

## 3. RSC on the wire

From the Running Speed and Cadence Service 1.0.1 ([spec](https://www.bluetooth.com/specifications/specs/html?src=rscs-v1-0-1_1754501104%2FRSCS_v1.0.1%2Fout%2Fen%2Findex-en.html), [GATT Specification Supplement](https://btprodspecificationrefs.blob.core.windows.net/gatt-specification-supplement/GATT_Specification_Supplement.pdf)):

- Mandatory: RSC Measurement (notify) and RSC Feature (read). Sensor Location and SC Control Point stay optional as long as their features (calibration, total distance, multiple locations) are not supported.
- RSC Measurement (0x2A53), little endian: Flags (1 byte), Instantaneous Speed (uint16, 1/256 m/s), Instantaneous Cadence (uint8, per minute). Stride length and total distance are optional and can be left out.
- The measurement is notified about once a second.
- Cadence is mandatory in every notification, and the spec defines no "unavailable" value. A treadmill has no cadence, so the firmware has to send something: 0, 255 or an estimate.

## 4. Cadence: the watch follows the foot pod

- Reported by users: a paired foot pod takes precedence over the watch's own sensor for cadence. ([Garmin forum](https://forums.garmin.com/apps-software/mobile-apps-web/f/garmin-connect-web/407682/rdp-not-counting-steps-nor-disatnce-if-hands-at-rest/1917304)) The QZ user in section 6 lost the watch's cadence reading once a bridge was connected.
- Garmin does not document what the watch shows when the pod sends 0, and other projects' reports conflict ([PRIOR-ART.md](PRIOR-ART.md), section 5). The plan's step 7 test, which sends 0, 85 and 170, settles it.
- RunBridge and TreadLink avoid the question by sending a cadence estimated from belt speed.
- Measured cadence needs a sensor that feels foot strikes. The NPE Runn uses accelerometers that pick up footstep vibration through the treadmill deck. Its maker warns that a cushioned deck softens the vibration and that cadence may be unreliable for walking ([NPE FAQ](https://support.npe.fit/hc/en-us/articles/360037484811-Runn-FAQs)). No open project has this working with a repository behind it ([PRIOR-ART.md](PRIOR-ART.md), section 7).

## 5. Existing bridges to learn from

- [TreadLink](https://github.com/nathanmarlor/treadlink): open source (MIT), ESP32-S3, NimBLE. It connects to an FTMS treadmill and advertises as an RSC foot pod. Its `ble_rsc_server` is the half we need. It has a simulated-data mode for testing a watch without a treadmill.
- [RunBridge](https://runbridge.dev): a closed-firmware nRF52840 adapter that does the same. Its [compatibility list](https://runbridge.dev/compatibility) separates treadmills it tested from ones customers reported.
- [QZ (qdomyos-zwift)](https://github.com/cagnulein/qdomyos-zwift): open source (GPL-3.0) app that bridges many proprietary and FTMS machines to Zwift and other apps.
- NPE Runn: an add-on optical belt speed sensor. It broadcasts both RSC and FTMS over Bluetooth ([the5krunner](https://the5krunner.com/2020/02/03/npe-runn-review-zwift-garmin/)) and measures cadence from footstep vibration through the deck, with accelerometers ([DC Rainmaker review](https://www.dcrainmaker.com/2020/01/treadmill-sensor-everything.html)).
- A longer list of RSC implementations, with their GATT tables, cadence handling and speed sensors, is in [PRIOR-ART.md](PRIOR-ART.md).

## 6. Domyos treadmills (Decathlon)

Decathlon's product pages, as collected by [Runkyz](https://runkyz.com/en/guides/domyos-treadmill-app) in October 2026:

| Model | Bluetooth |
|---|---|
| RUN100, RUN500, Challenge Run | FTMS |
| T900D | Not stated |
| T520B | None |
| T540C, T900C, Intense Run, Incline Run (older) | Vendor-specific, for the Domyos E Connected app |

- No Domyos treadmill was found that broadcasts RSC.
- On the RUN100 and RUN500, FTMS stays off until it is switched on in the E Connected app. Kinomap replaced E Connected as the official app in May 2025.
- FTMS did not work on a T540C for a Home Assistant user. ([forum thread](https://community.home-assistant.io/t/problem-to-use-ftms-integration-with-domyos-treadmill/1013458))
- Reports that a Domyos "works with Garmin" all go through a bridge. RunBridge lists the Run500 and T900D as customer-confirmed. A QZ user sent an Intense Run's speed to a Garmin Enduro 2 through QZ ([QZ issue 1699](https://github.com/cagnulein/qdomyos-zwift/issues/1699)). No first-hand report of a direct pairing was found.

## 7. FitShow (named in the Jogger manual)

- FitShow supplies the Bluetooth module and app used by several treadmill brands, Zipro included. An owner of one such treadmill captured the UART link between treadmill board and module at 4800 baud and could not get FTMS out of the module. The UART protocol is not decoded. ([Hacker News thread](https://news.ycombinator.com/item?id=41938149), [capture](https://pastebin.com/NCiQwr8T))
- Lead for step 2 of the plan: if the Jogger's console has pads for a Bluetooth module, they may carry the same UART link. This is a guess until the board is inspected.
