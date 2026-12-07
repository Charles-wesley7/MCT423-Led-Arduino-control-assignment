# Switch-to-LED Truth Table Control with Arduino (Wokwi and Tinkercad Simulation)

**Author:** Charles-Wesley Awodi, B.Eng. Mechatronics Engineering, AFIT Kaduna  
**Course:** _MCT423_  
**Matric No:** _U23MTE1063_

## 1. Overview

This project implements and simulates two input/output control systems in which four slide switches govern the state of four LEDs according to a defined truth table:

- **SW1** switches **all four** LEDs ON.
- **SW2** switches **LED1 and LED2** ON.
- **SW3** switches **LED3 and LED4** ON (the complementary pair to SW2).
- **SW4** switches **all** LEDs OFF and takes precedence over SW1, SW2, and SW3.

1. **Circuit 1 (Wokwi): Single-Arduino Setup.** One Arduino Uno reads the four switch inputs directly and controls the four LEDs.
2. **Circuit 2 (Tinkercad Circuits): Dual-Arduino Setup.** Arduino A samples the four switches along with a light sensor and transmits the readings via a serial connection. Arduino B receives the data stream, evaluates the truth table, and drives the LEDs.

Both circuits were manually wired and tested within their respective simulation environments.

## 2. Truth Table

Logic states: Switch ON = `1`, LED ON = `1`. LED1 and LED2 share the same output state, while LED3 and LED4 share the same output state.

Boolean expressions:
- $\text{LED1} = \text{LED2} = (\text{SW1} \lor \text{SW2}) \land \neg \text{SW4}$
- $\text{LED3} = \text{LED4} = (\text{SW1} \lor \text{SW3}) \land \neg \text{SW4}$

| SW1 | SW2 | SW3 | SW4 | LED1 | LED2 | LED3 | LED4 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

## 3. Tools Used

| Tool | Purpose | Link |
|---|---|---|
| Wokwi | Simulating Circuit 1 | https://wokwi.com |
| Tinkercad Circuits | Simulating Circuit 2 (supports multiple Arduinos in one workspace) | https://www.tinkercad.com/circuits |
| GitHub | Hosting source code, README documentation, and project report | https://github.com |

Because Wokwi restricts each project to a single microcontroller, Circuit 2 was built in Tinkercad Circuits.

## 4. Components List

| Component | Circuit 1 | Circuit 2 |
|---|---|---|
| Arduino Uno | 1 | 2 |
| Slide switch | 4 | 4 (connected to Arduino A) |
| LED | 4 | 4 (connected to Arduino B) |
| $220\ \Omega$ resistor | 4 | 4 (connected to Arduino B) |
| Photoresistor (LDR) | - | 1 (connected to Arduino A) |
| $10\ \text{k}\Omega$ resistor | - | 1 (voltage divider on Arduino A) |

## 5. Circuit 1: Step-by-Step Build (Wokwi)

1. Go to `wokwi.com`, select **New Project**, and choose **Arduino Uno**.
2. Click the blue **+** button to place 4 slide switches, 4 LEDs, and 4 resistors, setting each resistor value to $220\ \Omega$.
3. **Switches:** Wire the center pin of each slide switch to its assigned Arduino pin in the table below, connect pin 1 to `GND`, and leave pin 3 unconnected.
4. **LEDs:** Wire each designated Arduino output pin to one terminal of a $220\ \Omega$ resistor, connect the other terminal to the LED anode (`A`), and route the LED cathode (`C`) to `GND`.
5. Replace the default sketch with the code in `circuit1/sketch.ino`.
6. Click **Start** to run the simulation and verify every combination against the truth table.

| Component | Arduino Pin |
|---|---|
| SW1 (all LEDs ON) | D2 |
| SW2 (LED1 + LED2 ON) | D3 |
| SW3 (LED3 + LED4 ON) | D4 |
| SW4 (override: all OFF) | D5 |
| LED1 | D8 |
| LED2 | D9 |
| LED3 | D10 |
| LED4 | D11 |

All switch inputs are configured with `INPUT_PULLUP`, meaning a pin reads `LOW` when switched to `GND`. Consequently, the `GND` side corresponds to the `ON` state without requiring external pull-up resistors.

## 6. Circuit 2: Step-by-Step Build (Tinkercad)

1. Open Tinkercad and click **Create** > **Circuit**.
2. Add **2 Arduino Uno R3** boards to the canvas, designating them as **A** (transmitter) and **B** (receiver).
3. Place 4 slide switches, 1 photoresistor, 1 resistor ($10\ \text{k}\Omega$), 4 LEDs, and 4 resistors ($220\ \Omega$).

**Arduino A (Switches and Light Sensor)**

| Component | Wiring Connection |
|---|---|
| SW1–SW4 (center pins) | D2, D3, D4, D5 |
| SW1–SW4 (side pins) | GND |
| Photoresistor (terminal 1) | 5V |
| Photoresistor (terminal 2) | A0 and one leg of the $10\ \text{k}\Omega$ resistor |
| $10\ \text{k}\Omega$ resistor (remaining leg) | GND |

**Arduino B (LED Outputs)**

| Component | Wiring Connection |
|---|---|
| D2, D3, D4, D5 (LED1–LED4) | Each wired via a $220\ \Omega$ resistor to an LED anode |
| LED cathodes | GND |

**Inter-Board Connection (Hardware Serial)**

| Source (Arduino A) | Destination (Arduino B) |
|---|---|
| **TX (D1)** | **RX (D0)** |
| GND | GND (shared ground reference is mandatory) |

Always wire `TX` to `RX`; connecting `TX` directly to `TX` prevents serial communication.

**Uploading Code:** Click **Code** > **Text**, select each board from the top dropdown menu in the code editor, and paste the corresponding sketch:

- **Arduino A:** `circuit2/transmitter/transmitter.ino`
- **Arduino B:** `circuit2/receiver/receiver.ino`

Open Arduino B's **Serial Monitor**, then click **Start Simulation**.

## 7. How Circuit 2 Works

Every 100 ms, Arduino A formats a single CSV-style text line (such as `1010,512`) and transmits it at 9600 baud:

- The four-character binary prefix represents the states of SW1 through SW4 (`1` = ON).
- The integer following the comma represents the analog light-sensor reading (`0`–`1023`).

Arduino B parses each incoming line, validates its structure, evaluates the truth table to drive LED1–LED4, and logs the switch states, resulting LED pattern, and ambient light reading (labeled `DARK` or `BRIGHT`) to its Serial Monitor. If no valid packet arrives within 1 second, Arduino B turns off all LEDs and outputs `LINK LOST` so stale states are never displayed as active.

Communication relies on the built-in hardware UART (`D1` TX and `D0` RX). Arduino A avoids printing extra debug text because any serial output is transmitted directly to Arduino B.

## 8. Test Results

| Test Case | Expected Behavior | Observed Result |
|---|---|---|
| Circuit 1: all switches OFF | All LEDs OFF | _fill in_ |
| Circuit 1: SW1 ON only | All LEDs ON | _fill in_ |
| Circuit 1: SW2 ON only | LED1 and LED2 ON | _fill in_ |
| Circuit 1: SW3 ON only | LED3 and LED4 ON | _fill in_ |
| Circuit 1: SW1 + SW4 ON | All LEDs OFF | _fill in_ |
| Circuit 2: SW1 ON only | All LEDs ON on Arduino B | _fill in_ |
| Circuit 2: SW2 ON only | LED1 and LED2 ON on Arduino B | _fill in_ |
| Circuit 2: SW3 ON only | LED3 and LED4 ON on Arduino B | _fill in_ |
| Circuit 2: SW4 ON with others ON | All LEDs OFF on Arduino B | _fill in_ |
| Circuit 2: adjust light sensor | Arduino B logs updated reading and `DARK`/`BRIGHT` | _fill in_ |
| Circuit 2: disconnect TX-to-RX wire | Arduino B LEDs turn OFF and logs `LINK LOST` | _fill in_ |

## 9. Screenshots and Simulation Links

- **Circuit 1 (Wokwi):** https://wokwi.com/projects/482669255783467009
- **Circuit 2 (Tinkercad):** https://www.tinkercad.com/things/4usPqFKyGEe-switch-led-link-/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fthings%2F4usPqFKyGEe-smashing-bruticus-rottis&sharecode=ozNlOvN9dB_yN7lebtADpGZ0htzlSk3ibkx9RJISQHs
- **Screenshots:** _stored in the `screenshots/` directory_

## 10. Repository Structure

```text
switch-led-link/
├── README.md
├── circuit1/
│   └── sketch.ino
└── circuit2/
    ├── transmitter/transmitter.ino
    └── receiver/receiver.ino
```

## 11. Troubleshooting

- **LEDs remain off:** Verify LED polarity (anode connected to the resistor) and ensure all cathodes share a common `GND`.
- **Switch logic appears inverted:** This is normal behavior with `INPUT_PULLUP`; switching toward `GND` registers as `ON`.
- **No output on Receiver:** Confirm Arduino A's `TX (D1)` connects to Arduino B's `RX (D0)`, both boards share a common `GND`, and the transmitter and receiver sketches are uploaded to the correct boards.
- **Unchanging light-sensor value:** Check that the $10\ \text{k}\Omega$ resistor terminates at `GND` and the voltage-divider junction connects to analog pin `A0`.
