# MCT-423-LED-arduino-control-assignment-
Switch-to-LED Truth Table Control Using Arduino (Wokwi & Tinkercad)
Author: Abbas Dunamis
Program: B.Eng Mechatronics Engineering, AFIT Kaduna
Course: MCT423
Matric No: U23MTE1051
1. Project Overview
This project designs, builds, and simulates two input/output control systems in which four slide switches govern four LEDs according to a defined truth table:
 * SW1: Switches all four LEDs ON.
 * SW2: Switches LED1 and LED2 ON.
 * SW3: Switches LED3 and LED4 ON (distinct from the SW2 pair).
 * SW4: Switches all LEDs OFF, taking priority over SW1, SW2, and SW3.
Two simulation setups were constructed manually:
 * Circuit 1 (Wokwi): Uses a single Arduino Uno to read the four switches directly and drive the four LEDs.
 * Circuit 2 (Tinkercad Circuits): Uses two Arduino Uno boards. Arduino A reads the four switches and a photoresistor light sensor, transmitting the data over a serial line. Arduino B receives the data, evaluates the truth table, and drives the LEDs.
2. Truth Table & Logic
A switch in the ON position equals 1, and an illuminated LED equals 1. LED1 and LED2 always share the same state, and LED3 and LED4 always share the same state.
Boolean Logic Equations
Truth Table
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
3. Simulation & Development Tools
| Tool | Role in Project | Link |
|---|---|---|
| Wokwi | Simulates Circuit 1 (single-board setup) | https://wokwi.com |
| Tinkercad Circuits | Simulates Circuit 2 (supports multiple Arduinos in one circuit) | https://www.tinkercad.com/circuits |
| GitHub | Hosts source code, documentation (README.md), and report files | https://github.com |
> Note: Wokwi supports one Arduino per project file, so Tinkercad Circuits was used for the dual-Arduino configuration in Circuit 2.
> 
4. Bill of Materials
| Component | Circuit 1 | Circuit 2 |
|---|---|---|
| Arduino Uno | 1 | 2 |
| Slide switch | 4 | 4 (connected to Arduino A) |
| LED | 4 | 4 (connected to Arduino B) |
| 220 \Omega resistor | 4 | 4 (connected to Arduino B) |
| Photoresistor (LDR) | — | 1 (connected to Arduino A) |
| 10 k$\Omega$ resistor | — | 1 (voltage divider on Arduino A) |
5. Circuit 1 Assembly Guide (Wokwi)
 * Go to wokwi.com, select New Project, and choose Arduino Uno.
 * Use the blue + button to add 4 slide switches, 4 LEDs, and 4 resistors, setting each resistor to 220 \Omega.
 * Wire the switches: Connect each switch's center pin to its designated Arduino digital pin below, wire pin 1 to GND, and leave pin 3 unconnected.
 * Wire the LEDs: Connect each assigned Arduino output pin to one end of a 220 \Omega resistor, connect the other end of the resistor to the LED anode (A), and connect the cathode (C) to GND.
 * Paste circuit1/sketch.ino into the editor in place of the starter sketch.
 * Click Start and verify each switch combination against the truth table.
Pin Mapping (Circuit 1)
| Function | Arduino Pin |
|---|---|
| SW1 (all ON) | D2 |
| SW2 (LED1 + LED2) | D3 |
| SW3 (LED3 + LED4) | D4 |
| SW4 (all OFF priority) | D5 |
| LED1 | D8 |
| LED2 | D9 |
| LED3 | D10 |
| LED4 | D11 |
Because the sketch configures the switch pins with INPUT_PULLUP, pulling a pin to GND reads as LOW. Consequently, sliding a switch toward the GND side represents the ON state without needing external pull-up resistors.
6. Circuit 2 Assembly Guide (Tinkercad)
 * Open Tinkercad, click Create, and choose Circuit.
 * Place two Arduino Uno R3 boards on the workspace and label them A (transmitter) and B (receiver).
 * Add 4 slide switches, 1 photoresistor, 1 10 k$\Omega$ resistor, 4 LEDs, and 4 220 \Omega resistors.
Arduino A Wiring (Switches & Light Sensor)
| Component & Terminal | Connection |
|---|---|
| SW1–SW4 center pins | D2, D3, D4, D5 |
| SW1–SW4 side pins | GND |
| Photoresistor leg 1 | 5V |
| Photoresistor leg 2 | A0 and one terminal of the 10 k$\Omega$ resistor |
| 10 k$\Omega$ resistor other terminal | GND |
Arduino B Wiring (LED Outputs)
| Arduino B Pin | Connection |
|---|---|
| D2, D3, D4, D5 (LED1–LED4) | Each through a 220 \Omega resistor to an LED anode |
| LED cathodes | GND |
Serial Interconnect Between Boards
| Source | Destination |
|---|---|
| A: TX (D1) | B: RX (D0) |
| A: GND | B: GND (shared ground reference is required) |
> Important: Cross-connect TX to RX (never TX to TX) and tie both GND pins together.
> 
Uploading Code & Running Simulation
 * Open Code > Text, select each board from the top code-panel dropdown, and paste the corresponding sketch:
   * Arduino A: circuit2/transmitter/transmitter.ino
   * Arduino B: circuit2/receiver/receiver.ino
 * Open Arduino B's Serial Monitor, then click Start Simulation.
7. How Circuit 2 Operates
At 9600 baud every 100 ms, Arduino A formats a single comma-terminated line such as 1010,512,:
 * The first four digits represent the states of SW1–SW4 (1 = ON, 0 = OFF).
 * The value following the comma is the analog light-sensor reading (0–1023).
Arduino B parses each incoming line, validates its structure, applies the truth table to drive LED1–LED4, and outputs the switch state string, LED pattern, and sensor reading (labeled DARK or BRIGHT) to its Serial Monitor. If no valid message arrives for 1 second, Arduino B extinguishes all LEDs and prints LINK LOST so stale states are never mistaken for live inputs.
Communication uses the built-in hardware UART (D1 TX and D0 RX). Arduino A avoids extra debug prints so stray text does not corrupt the serial stream.
8. Test Matrix
| Test Case | Expected Output | Observed Result |
|---|---|---|
| Circuit 1: All switches OFF | All LEDs OFF | To be filled |
| Circuit 1: SW1 only | All LEDs ON | To be filled |
| Circuit 1: SW2 only | LED1, LED2 ON | To be filled |
| Circuit 1: SW3 only | LED3, LED4 ON | To be filled |
| Circuit 1: SW1 + SW4 | All LEDs OFF | To be filled |
| Circuit 2: SW1 only | All LEDs ON on B | To be filled |
| Circuit 2: SW2 only | LED1, LED2 ON on B | To be filled |
| Circuit 2: SW3 only | LED3, LED4 ON on B | To be filled |
| Circuit 2: SW4 with other switches ON | All LEDs OFF on B | To be filled |
| Circuit 2: Vary light sensor level | B displays updated value & DARK/BRIGHT | To be filled |
| Circuit 2: Disconnect TX-to-RX wire | B turns LEDs OFF & prints LINK LOST | To be filled |
9. Simulation Links & Media
 * Circuit 1 (Wokwi): https://wokwi.com/projects/482669255783467009
 * Circuit 2 (Tinkercad): https://www.tinkercad.com/things/4usPqFKyGEe-switch-led-link-/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fthings%2F4usPqFKyGEe-smashing-bruticus-rottis&sharecode=ozNlOvN9dB_yN7lebtADpGZ0htzlSk3ibkx9RJISQHs
 * Screenshots: Stored under the screenshots/ directory.
10. Repository Layout
switch-led-link/
├── README.md
├── circuit1/
│   └── sketch.ino
└── circuit2/
    ├── transmitter/transmitter.ino
    └── receiver/receiver.ino

11. Troubleshooting
 * An LED stays OFF: Verify LED polarity (anode toward the 220 \Omega resistor) and confirm the cathode is tied to GND.
 * Switch behavior feels reversed: Normal for INPUT_PULLUP; moving the slider toward the GND side sets the active LOW (ON) state.
 * Nothing appears on Arduino B's Serial Monitor: Check that A's TX (D1) connects to B's RX (D0), both boards share a common GND, and each board has its own sketch (transmitter.ino on A, receiver.ino on B).
 * Light sensor reading stays constant: Make sure the 10 k$\Omega$ resistor connects to GND and the node between the photoresistor and resistor connects to A0.
