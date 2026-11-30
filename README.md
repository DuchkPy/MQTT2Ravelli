| :warning: WARNING          |
|:---------------------------|
| Currently in beta ...      |
| This beta is working for me, waiting for your comments and remarks      |

Interested by another protocol, see [Python 2 Ravelli](https://github.com/DuchkPy/Python2Ravelli)

# MQTT2Ravelli:
Add a way to drive Ravelli’s stove using MQTT with an Esp8266 plugged on to the serial port..

Add home automation on Ravelli's stoves that are using TOUCH remote control: ![touch remote](./Documentation/img/touch_remote.jpg)

This remote can be plugged on the stove, and this project is using the discussion protocole between the remote and the stove.
So with this project, you will be able to replace the remote control, to drive the stove and collect more details in real time.

# List of possible interaction with the stove:
## Action:
- Switch On or Off
- Send the room temperature (for stove power regulation)
- Send requested room temperature
- Send requested heat power (integer between 1 and 5)
- Send front fan power (integer between 0 and 6)
- Clean the fireplace

## Information:
- Stove status
- Current room temperature requested
- Current heat power requested
- Current front fan power
- Screw loading time
- Counter (partial, total, and number of start-ups)
- Temperature of exhaust gases
- Temperature of the electronic

# Known issues:
1. The ESP may not start when plugging in the board. Best is to switch off the stove, plug the board then switch on the sotve.
2. `ExhaustTemperature` return error message (the reply is 9 bytes, not 8: fixed in the sketch, to be confirmed on a stove)
3. `ElectronicTemperature` return incorrect temperature (wrong byte read, value now divided by 2: fixed in the sketch, to be confirmed on a stove)

# Schematic:
![Circuit](./Documentation/img/Circuit.png?raw=true)

**The picture does not include yet the changes listed in [Documentation/WIRING_FIXES.md](./Documentation/WIRING_FIXES.md)** (3.3 V divider on `ESP_IN`, decoupling capacitor, pull-up on `STOVE_OUT`). Please read it before building the board.

## BOM:
### Wire harness:
- 3x Contacts: SXH-002T-P0.6 from JST (XH Series, Socket, Crimp, 26 AWG, Tin Plated Contacts, JST XH Series Housings)
- 1x Housing: XHP-4 from JST (XH Series, Receptacle, 4 Positions, 2.5 mm, SXH Crimp Contacts)
- Wire: 22AWG / 0,326mm². JST recommends 26AWG / 0.129mm², but it's too thin, and the 22AWG is the wire size used by Ravelli.

### Board:
- 1x Diode (D1): 1N4148
- 1x Transistor (Q1): 2N2222
- 1x Resistance (R1): 10 kΩ
- 1x Resistance (R2): 1 kΩ
- 1x Resistance (R3): 47 kΩ (pull-up on `STOVE_OUT`, see WIRING_FIXES.md)
- 1x Resistance (R4): 2.2 kΩ and 1x Resistance (R5): 3.3 kΩ (divider 5 V -> 3 V on `ESP_IN`)
- 1x Capacitor (C1): 100 nF ceramic (decoupling of the 74ACT00)
- 1x Capacitor (C2): 100 to 470 µF / 10 V (optional, close to the ESP)
- 1x NAND gate: 74ACT00, could be replace by a NOR  or NOT GATE  (not tested yet)
- 1x ESP8266, Wemos D1 mini or NodeMCU (not tested yet)
- 1x 3 wire connector if on a proto board
- Optional hopper level sensor: 1x HC-SR04 (5 V) with a 2.2 kΩ / 3.3 kΩ divider on its ECHO pin (see WIRING_FIXES.md)

# Not yet implemented:
- chrono thermostat
- date and time
- confort climate
- alarm list
