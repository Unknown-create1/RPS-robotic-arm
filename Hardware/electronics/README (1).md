# Electronics: Rock-Paper-Scissors Robotic Hand

This folder contains the electronics design for the robotic hand: a KiCad schematic of a power and interface board.

> **Note: this is a very first version (Rev A).** It is a starting point, and it will be modified as the mechanics, the motor choices and the tests move forward.

## What I did

I designed the schematic in KiCad (`rps-kicad-projects.kicad_sch`). The board does four things:

1. **Powers the 5 finger servos (MG90S).** A 5 V adapter goes through a switch and a 3 A fuse. Two capacitors (1000 µF and 100 nF) smooth the current spikes, and a red LED shows that the power is on. The power then goes to the PCA9685 servo driver.

2. **Connects the ESP32-S3 to the PCA9685.** The ESP32-S3 sends the servo positions over I2C (SDA, SCL). An output-enable pin (OE) can switch all servo outputs off. A jumper (JP1) lets the ESP32 be powered from the 5 V rail; it must be removed when USB is plugged in.

3. **Adds a status LED and a start button** on two ESP32 pins.

4. **Drives the forearm stepper motor.** A separate 12 V supply (switch, 2 A fuse, 100 µF capacitor) feeds a stepper driver module. The ESP32 controls it with STEP, DIR and EN signals, and a limit switch is read on the LIMIT pin.

## Why these choices

| Choice | Reason |
|---|---|
| **PCA9685 servo driver** | It generates the 50 Hz servo signals in hardware, so the ESP32 only needs 2 wires (I2C) for 5 servos. This keeps ESP32 pins free for the stepper and the other signals, and it simplifies the wiring. |
| **ESP32-S3** | Programming, power and serial communication go through a single USB cable, and it has I2C and enough free pins. |
| **Separate power for servos and stepper** | Servos and stepper motors create current spikes and noise. If they shared a supply with the ESP32, they could make it reset. Only the grounds are shared, so the signals still have a common reference. |
| **Switch, then fuse, first on each power line** | The switch allows safe handling and testing (servos off while the ESP32 stays on). The fuse protects the wiring if there is a short circuit or a blocked motor. |
| **Capacitors on the servo rail** | A servo needs a sudden burst of current when it starts. The 1000 µF capacitor supplies it so the voltage does not drop, and the 100 nF one filters fast noise. |
| **Output-enable (OE) pin** | It keeps the servos still while the ESP32 boots, and works as an emergency stop. |
| **Jumper JP1 for powering the ESP32 from the rail** | It allows standalone use on the adapter. It is a jumper, and not a permanent link, so there is no conflict with USB power during development. |
| **Status LED and start button** | A simple way to see the state of the system and to start a round or a test without a computer. |
| **Perfboard build, with a PCB layout on a 2.54 mm grid** | The design is still changing, so a hand-built board is quick to modify. The same layout drawing is the blueprint for the perfboard, and a PCB can be ordered later once the design is stable. |

## ESP32-S3 pins used

| Signal | GPIO | Use |
|---|---|---|
| SDA / SCL | 8 / 9 | I2C to the PCA9685 |
| OE | 17 | PCA9685 output enable |
| LED | 4 | Status LED |
| BTN | 5 | Start button |
| STEP / DIR / EN | 6 / 7 / 15 | Stepper driver |
| LIMIT | 16 | Limit switch |

GPIO numbers follow the ESP32-S3-DevKitC-1 pinout.
