# Wiring review

Two versions of the schematic exist in the history. Both use the same analog front end (Q1 / R1 / D1) and the same two
buffers made of four logic gates; they differ by the logic IC and its supply.

| | Commit `4328416` (HCF4001BE) | Latest `Circuit.png` (74ACT00) |
|---|---|---|
| Gates | 4001 = 4x NOR, used as 2 buffers (inputs tied) | 7400 = 4x NAND, used as 2 buffers (inputs tied) |
| IC supply | **3.3 V** (Wemos `3V3` pin) | **5 V** |
| Level on the ESP pins | 3.3 V, direct | 5 V on `ESP_IN`: needs a divider |
| Output drive | weak (4000B CMOS) | strong (24 mA) |
| R2 (1 kΩ) | absent | present |
| Transistor label | 2N2222 | "2N222" (typo) |

Both pass the pin check: **D8/GPIO15 = TX** drives the gates towards the stove and **D7/GPIO13 = RX** receives the stove,
which matches `Serial.swap()` in the sketch. All gate inputs are tied, none is left floating.
Pin-by-pin netlist of the HCF4001BE version, as drawn in `4328416`:

| IC pin | Net |
|---|---|
| 1 (A), 2 (B) | collector of Q1 |
| 3 (J) | pins 5 (C) and 6 (D) |
| 4 (K) | D7 / GPIO13 (RX) |
| 12 (G), 13 (H) | D8 / GPIO15 (TX) |
| 11 (M) | pins 8 (E) and 9 (F) |
| 10 (L) | node D1 cathode / R1 (after the changes below: through R2) |
| 14 (VDD) / 7 (VSS) | `3V3` / GND |

## Build with the HCF4001BE (3.3 V)
Do **not** power the 4001 from 5 V: its input high threshold is about 0.7 x VDD (3.5 V at 5 V), above what the ESP outputs.
The datasheet recommends 3 to 20 V but only guarantees the electrical parameters at 5, 10 and 15 V, and an input must never
exceed VDD + 0.5 V. Keep VDD = 3.3 V and never connect a 5 V signal directly to a gate input.

| Ref | Value | Connect between | Why |
|-----|-------|-----------------|-----|
| R3 | 47 kΩ | pins 1/2 (collector of Q1) and **3V3** (not 5 V) | The collector is connected to nothing else: when Q1 is off the CMOS input floats. Pulling it to 3.3 V also gives a clean 5 V to 3.3 V translation of the stove signal. |
| R2 | 1 kΩ | pin 10 (L) and the node D1 cathode / R1 | Same as in the 74ACT00 version. If the stove line idles at 5 V, D1 is forward biased by the 3.3 V output; R2 limits the current. |
| C1 | 100 nF ceramic | pin 14 and pin 7, close to the IC | Decoupling. |
| Q1 | 2N2222 | (label) | OK in this schematic, wrong in the newer one. |
| C2 | 100 to 470 µF / 10 V | 5 V and GND, close to the ESP | Optional. Wi-Fi bursts draw a few hundred mA from the stove's 5 V pin. Possible (unverified) cause of known issue 1. |

No divider is needed on D7: the 4001 outputs 3.3 V.

Limits of this version, to check on the real stove:
- The 4001 outputs are weak and their low-level current is not guaranteed at 3.3 V. The ESP side does not care, but pin 10 has to pull the stove line low through D1 and R2.
  Measure the low level on the stove line while the ESP transmits: it must stay below the stove's low threshold (about 0.8 V for TTL-type inputs).
- Speed is not an issue (4800 baud).
- If the line idles at 5 V, D1 clamps its high level to about 3.9 V while the ESP is idle. Check that the stove still reads it as high.
  If not, use the 74ACT00 / 74HCT00 version below.

## Build with the 74ACT00 (5 V), latest schematic
| Ref | Value | Connect between | Why |
|-----|-------|-----------------|-----|
| R4 | 2.2 kΩ | IC1 pin 8 (`O3`) and `ESP_IN` | The IC is powered from 5 V, so its output is 5 V; the ESP8266 GPIOs are 3.3 V devices. R4 + R5 give 5 V x 3.3/5.5 = 3.0 V (3.3 V at 5.5 V; still above V_IH = 2.5 V at 4.5 V). |
| R5 | 3.3 kΩ | `ESP_IN` (D7/GPIO13) and GND | See R4. |
| C1 | 100 nF ceramic | IC1 pin 14 and pin 7 | Decoupling. |
| R3 | 47 kΩ | `STOVE_OUT` (IC1 pins 12/13) and **5 V** | Same floating-collector issue. |
| Q1 | 2N2222 | (label) | Typo "2N222". |
| C2 | 100 to 470 µF / 10 V | 5 V and GND, close to the ESP | Optional. |

A 74HCT00 is a drop-in alternative (TTL input thresholds, so the 3.3 V of the ESP is read as high).

## Optional hopper sensor (HC-SR04, 5 V), both versions
| Sensor pin | Connect to |
|------------|-----------|
| VCC / GND | 5 V / GND |
| TRIG | D6 (GPIO12) directly |
| ECHO | **through a divider**: 2.2 kΩ in series, then D5 (GPIO14), with 3.3 kΩ from D5 to GND (ECHO is a 5 V output) |

Use an HC-SR04P (3.3 V version) if you prefer no divider. D6 and D5 do not conflict with GPIO13/15.

## Measure before changing anything else
These points depend on how the stove drives the line and cannot be decided from the pictures alone.
1. **Idle level of the signal wire** (J1 pin 3), stove on, ESP unplugged: 5 V or 3.3 V? This decides whether D1 is forward biased (see above).
2. **Idle level of Q1's collector** (IC pins 1/2) once R3 is fitted: steady 3.3 V (or 5 V in the 74ACT version), dropping to about 0 V when the stove pulls the line low. Without R3 it may float.
3. **Echo.** The sketch assumes the ESP hears its own bytes on `ESP_IN` (it discards `QueryL` bytes before the reply). With this front end the base of Q1 follows the ESP output, so the transistor may stay off while the ESP transmits and you would hear nothing.
   Capture `ESP_OUT` and `ESP_IN` (logic analyser, 4800 baud) while sending a request. If there is no echo, the *code* must change (stop skipping the echo bytes), not the wiring.
4. **Boot.** D8/GPIO15 is low while the ESP boots, so the diode pulls the stove line low for the boot time. May be related to known issue 1.

## Repository
`Documentation/img/circuit.png` (lower case) was a byte-identical copy of `Circuit.png`: the two names collide on Windows and macOS. The README only references `Circuit.png`, so the copy is removed.
Neither picture is redrawn here: apply the changes in the schematic editor and export again.
