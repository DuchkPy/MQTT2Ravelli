# Wiring review of `Circuit.png`

`Circuit.png` was reviewed against the sketch (`Serial.swap()`: RX = D7/GPIO13, TX = D8/GPIO15). What is consistent
and what must change is listed below. `Circuit.png` itself has **not** been redrawn: apply the changes in the schematic
editor, then export the picture again.

## What is already correct
- `ESP_IN` is on D7/GPIO13 and `ESP_OUT` on D8/GPIO15: this matches `Serial.swap()`.
- The four NAND gates of the 74ACT00 are used as two non-inverting buffers (inputs tied together), no input is left floating.
  `ESP_OUT -> pins 1,2 -> pin 3 -> pins 4,5 -> pin 6 (STOVE_IN)` and `STOVE_OUT -> pins 13,12 -> pin 11 -> pins 10,9 -> pin 8 (ESP_IN)`.
- The ACT family accepts 3.3 V inputs (TTL thresholds): `ESP_OUT` can drive the gate while it is powered from 5 V.
- The optional HC-SR04 uses D6 (GPIO12) and D5 (GPIO14): no conflict with GPIO13/15.

## Changes to apply
| Ref | Value | Connect between | Why |
|-----|-------|-----------------|-----|
| R4 | 2.2 kΩ | IC1 pin 8 (`O3`) and `ESP_IN` | The 74ACT00 is powered from 5 V, so its output is 5 V. The ESP8266 GPIOs are 3.3 V devices (not 5 V tolerant). R4 + R5 form a divider: 5 V x 3.3/5.5 = 3.0 V (3.3 V at 5.5 V, still above V_IH = 2.5 V at 4.5 V). |
| R5 | 3.3 kΩ | `ESP_IN` (D7/GPIO13) and GND | See R4. |
| C1 | 100 nF ceramic | IC1 pin 14 (VCC) and pin 7 (GND), as close to the chip as possible | Missing decoupling on a fast logic IC fed through a long cable. |
| Q1 | 2N2222 | (label) | The part is a 2N2222, the schematic and the BOM said "2N222". |
| R3 | 47 kΩ | `STOVE_OUT` (IC1 pins 12/13) and 5 V | **Probable defect, see measurement 1.** `STOVE_OUT` is the collector of Q1 and is connected to nothing else: when Q1 is off the gate input floats. A weak pull-up gives it a defined level and does not disturb the stove (0.1 mA). |
| C2 | 100 to 470 µF / 10 V | 5 V and GND, close to the ESP | Optional. Wi-Fi bursts draw a few hundred mA from the stove's 5 V pin. Possible (unverified) cause of known issue 1 (the ESP does not always start). |

### Optional hopper sensor (HC-SR04, 5 V)
| Sensor pin | Connect to |
|------------|-----------|
| VCC / GND | 5 V / GND |
| TRIG | D6 (GPIO12) directly (3.3 V is enough to trigger it) |
| ECHO | **through a divider**: 2.2 kΩ in series, then D5 (GPIO14), with 3.3 kΩ from D5 to GND. ECHO is a 5 V output. |

Use an HC-SR04P (3.3 V version) if you prefer no divider.

## Measure before changing anything else
These points depend on how the stove drives the line and cannot be decided from the picture alone.
1. **Idle level of `STOVE_OUT`** (IC1 pin 12/13), stove on, ESP idle: it must be a steady 0 V or 5 V. A drifting or in-between value means the pull-up R3 is needed.
2. **Echo.** The sketch assumes the ESP hears its own bytes on `ESP_IN` (it discards `QueryL` bytes before the reply). Capture `ESP_OUT` and `ESP_IN` (logic analyser, 4800 baud) while sending a request. If there is no echo on `ESP_IN`, the *code* must change (do not skip the echo bytes), not the wiring. Tell the maintainer.
3. **Boot.** D8/GPIO15 is low while the ESP boots, so `STOVE_IN` is low and the diode pulls the stove line to about 0.6 V for the boot time. Check the line level and its duration during a power-on; this may be related to known issue 1.

## Repository
`Documentation/img/circuit.png` (lower case) was a byte-identical copy of `Circuit.png`: the two names collide on Windows and macOS. The README only references `Circuit.png`, so the copy is removed.
