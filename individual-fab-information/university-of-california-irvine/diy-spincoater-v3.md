# DIY Spincoater v3

The following pages document an open source spincoater built by the Irvine Hacker Fab. It spins a wafer at a set speed (or speeds) so that a liquid like photoresist spreads into a thin, even film.

It fits 3-4 inch wafers with a swappable vacuum chuck and drives a standard RC brushless motor and ESC with a 50 Hz PWM signal from an ESP32. It can run alone from its touchscreen, or from a PC with a terminal app that runs speed profiles and logs the motor data.

> \[!WARNING] V3 is still being built. Most of the parts lists, photos, CAD exports and data in this repo are from earlier builds and will change. Check the <a href="https://cad.onshape.com/documents/92eb9cb52198894acd4b607c/v/db3ac1a34d2a62ffda81dc34/e/fb45d9e7be92a57d799034dd" target="_blank">Onshape document</a> and the latest release before ordering parts or printing.

<figure><img src="../../.gitbook/assets/2026-05-07-v3-assembled.jpg" alt="V3 spin coater, May 2026"><figcaption></figcaption></figure>

### Specs

These describe the current build and may change.

|                  | V3                                                             |
| ---------------- | -------------------------------------------------------------- |
| Wafer size       | 3-4 in                                                         |
| Chuck            | Swappable vacuum chuck, 12V mini vacuum pump (8 L/min)         |
| Tested speeds    | 500-5000 RPM, within 0.35% of the setpoint once settled (test) |
| Motor            | HobbyStar 3300KV sensored 540 brushless motor, belt driven     |
| Motor controller | HobbyStar TS80A sensored ESC, 50 Hz PWM                        |
| Controller board | ESP32-DevKitC-32E                                              |
| Display          | 2.8 in. ILI9341 SPI touchscreen                                |
| Power input      | 12V 10A DC adapter (5.5 x 2.5 mm barrel jack)                  |

## Building the hardware

<figure><img src="../../.gitbook/assets/v34-r1-assembly.png" alt="V34 R1 assembly"><figcaption></figcaption></figure>

### CAD

The V3 design is on Onshape: <a href="https://cad.onshape.com/documents/92eb9cb52198894acd4b607c/v/db3ac1a34d2a62ffda81dc34/e/fb45d9e7be92a57d799034dd" target="_blank">Spin Coater V34 R1</a>. That link is pinned to the version these files were exported from.

We have a STEP file for every part the team designed. Purchased parts (bearings, motor, belt, metal pulley) aren't included; see the bill of materials for those. Most slicers (PrusaSlicer, OrcaSlicer, Bambu Studio) can open STEP files directly.​

#### Drivetrain

<figure><img src="../../.gitbook/assets/v34-r1-drivetrain.png" alt=""><figcaption></figcaption></figure>

#### Section view

<figure><img src="../../.gitbook/assets/v34-r1-section.png" alt=""><figcaption></figcaption></figure>

### Printed parts

From the V34 R1 export.

<table><thead><tr><th>Part</th><th data-type="files">File</th><th>Qty</th></tr></thead><tbody><tr><td>Bottom plate</td><td><a href="../../.gitbook/assets/bottom-plate.step">bottom-plate.step</a></td><td>1</td></tr><tr><td>Top plate</td><td><a href="../../.gitbook/assets/top-plate.step">top-plate.step</a></td><td>1</td></tr><tr><td>Left support</td><td><a href="../../.gitbook/assets/left-support.step">left-support.step</a></td><td>1</td></tr><tr><td>Right support</td><td><a href="../../.gitbook/assets/right-support.step">right-support.step</a></td><td>1</td></tr><tr><td>Top bearing mount</td><td><a href="../../.gitbook/assets/top-bearing-mount.step">top-bearing-mount.step</a></td><td>1</td></tr><tr><td>Center shaft</td><td><a href="../../.gitbook/assets/center-shaft.step">center-shaft.step</a></td><td>1</td></tr><tr><td>Slip ring</td><td><a href="../../.gitbook/assets/slip-ring.step">slip-ring.step</a></td><td>1</td></tr><tr><td>Plate carrier (chuck)</td><td><a href="../../.gitbook/assets/plate-carrier.step">plate-carrier.step</a></td><td>1</td></tr><tr><td>Shaft pulley (72T)</td><td><a href="../../.gitbook/assets/shaft-pulley-72t.step">shaft-pulley-72t.step</a></td><td>1</td></tr><tr><td>Motor mount</td><td><a href="../../.gitbook/assets/motor-mount.step">motor-mount.step</a></td><td>1</td></tr><tr><td>Left motor mount support</td><td><a href="../../.gitbook/assets/left-motor-mount-support.step">left-motor-mount-support.step</a></td><td>1</td></tr><tr><td>Right motor mount support</td><td><a href="../../.gitbook/assets/right-motor-mount-support.step">right-motor-mount-support.step</a></td><td>1</td></tr><tr><td>Inside vase</td><td><a href="../../.gitbook/assets/inside-vase.step">inside-vase.step</a></td><td>1</td></tr><tr><td>Outside vase</td><td><a href="../../.gitbook/assets/outside-vase.step">outside-vase.step</a></td><td>1</td></tr><tr><td>Left wall</td><td><a href="../../.gitbook/assets/left-wall.step">left-wall.step</a></td><td>1</td></tr><tr><td>Right wall</td><td><a href="../../.gitbook/assets/right-wall.step">right-wall.step</a></td><td>1</td></tr><tr><td>Back wall</td><td><a href="../../.gitbook/assets/back-wall.step">back-wall.step</a></td><td>1</td></tr><tr><td>Screen wall</td><td><a href="../../.gitbook/assets/screen-wall.step">screen-wall.step</a></td><td>1</td></tr><tr><td>Screen</td><td><a href="../../.gitbook/assets/screen.step">screen.step</a></td><td>1</td></tr><tr><td>30 mm standoff</td><td><a href="../../.gitbook/assets/30mm-standoff.step">30mm-standoff.step</a></td><td>4</td></tr></tbody></table>

### Bill of materials

The following file lists the purchased parts in the current build. It's approximate: quantities, prices and links are still being filled in from the team's order sheet.

{% file src="../../.gitbook/assets/bom.csv" %}

## Assembly

<figure><img src="../../.gitbook/assets/v34-r1-section-closeup.png" alt="Section view of the drivetrain"><figcaption></figcaption></figure>

### Frame and supports

<figure><img src="../../.gitbook/assets/2025-11-17-frame-and-vase-print.jpg" alt="Frame and vase"><figcaption></figcaption></figure>

### Center shaft, bearings and slip ring

<figure><img src="../../.gitbook/assets/2025-11-19-center-shaft-print.jpg" alt=""><figcaption></figcaption></figure>

### Motor, mount and belt

<figure><img src="../../.gitbook/assets/2026-02-04-motor-top-plate-print.jpg" alt="Motor top plate"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/2026-02-11-belt-drive-closeup.jpg" alt="Belt drive"><figcaption></figcaption></figure>

### Vacuum chuck

<figure><img src="../../.gitbook/assets/2026-02-11-chuck-in-vase.jpg" alt="Chuck in the vase"><figcaption></figcaption></figure>

### Enclosure, electronics and screen

<figure><img src="../../.gitbook/assets/2026-04-30-enclosure-panels.jpg" alt="Enclosure panels"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/2026-05-07-enclosure-open-top.jpg" alt="Enclosure open"><figcaption></figcaption></figure>

See <a href="https://github.com/irvinehackerfab/spincoater/blob/7723b41aedae02695b2a962efd26dd9ed612428c/docs/build-log.md" target="_blank">the build log</a> for more photos.

## Wiring

The ESP32 pin layout is kept with the firmware so it stays in sync with the code: <a href="https://github.com/irvinehackerfab/spincoater/blob/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/cross/esp32/README.md#pin-layout" target="_blank">https://github.com/irvinehackerfab/spincoater/blob/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/cross/esp32/README.md#pin-layout</a>

### Power board

Everything runs from a 12V 10A adapter. A buck converter steps it down to 5V for the ESP32, and an IRLZ44N MOSFET switches the 12V vacuum pump from an ESP32 GPIO pin. The ESC gets 12V through the power switch and the E-stop.

WARNING: The schematic and/or perfboard may be outdated.

#### Schematic

<figure><img src="../../.gitbook/assets/power-board-schematic.png" alt="Power board schematic"><figcaption></figcaption></figure>

#### Hand-drawn perfboard layout

<figure><img src="../../.gitbook/assets/power-board-hand-drawn.jpg" alt="Power board layout"><figcaption></figcaption></figure>

#### ESC sensor port

Stick a dupont into one of the hall ports.

<figure><img src="../../.gitbook/assets/2025-11-03-esc-sensor-port-pinout.jpg" alt="ESC sensor port pinout"><figcaption></figcaption></figure>

### Inside the enclosure

<figure><img src="../../.gitbook/assets/2026-05-08-wiring-side-panel-open.jpg" alt="Wiring, side panel open"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/2026-05-08-wiring-back-panel-open.jpg" alt="Wiring, back panel open"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/2026-05-07-esp32-perfboard.jpg" alt="ESP32 perfboard"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/2026-05-07-screen-and-board-stack.jpg" alt="Screen and board stack"><figcaption></figcaption></figure>

### Operation

#### From the touchscreen

Unplug the 5V and GND from the ESP32 screw terminals and connect your PC to the ESP32 USB port. Flash the <a href="https://github.com/irvinehackerfab/spincoater/tree/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/cross/esp32#spincoater" target="_blank">spincoater</a>program. It runs the spincoater at one RPM for a set number of seconds, both picked on the touchscreen. If you want, you can unplug the USB and reconnect 5V and GND.

#### From a PC

1. Unplug the 5V and GND from the ESP32 screw terminals and connect your PC to the ESP32 USB port.
2. Flash the <a href="https://github.com/irvinehackerfab/spincoater/tree/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/cross/esp32#spincoater" target="_blank">spincoater\_with\_pc</a>program.
3. Connect the PC to the ESP32's USB port and run <a href="https://github.com/irvinehackerfab/spincoater/tree/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/host_tui" target="_blank">host\_tui</a> in a terminal. The program is available as a precompiled Windows executable on <a href="https://github.com/irvinehackerfab/spincoater/releases" target="_blank">the releases page</a>.
4. Load a motion profile, which is a CSV of plate RPM setpoints over time. The spincoater will linearly interpolate between setpoints. Examples are in [motion\_profiles](https://github.com/irvinehackerfab/spincoater/tree/7723b41aedae02695b2a962efd26dd9ed612428c/code/rust/motion_profiles).

A motion profile must have the header `rpm,time (micros)`, and it can't set an RPM at time 0:

```csv
rpm,time (micros)
8000,10000
8000.5,30000000
```

The program logs all motor data to `logs/motor_data/<date>.csv` in the current directory.
