# Arduino 4 DC Motors Simulation

## Project Description
This project controls four DC motors using two L293D motor driver ICs and an Arduino Uno R3.

## Components
- Arduino Uno R3
- 2 L293D Motor Driver ICs
- 4 DC Motors
- 9V Battery
- Breadboard
- Jumper Wires

## Motor Connections

### L293D #1
- Motor 1: Pins 3 and 6
- Motor 2: Pins 11 and 14
- Arduino Pins: D2, D3, D4, D5

### L293D #2
- Motor 3: Pins 3 and 6
- Motor 4: Pins 11 and 14
- Arduino Pins: D6, D7, D8, D9

## Movement Sequence
1. Forward for 30 seconds.
2. Backward for 60 seconds.
3. Turn right and left alternately for 60 seconds.

## Power
The motors are powered using a 9V battery through the L293D motor drivers.
The Arduino and L293D logic pins use 5V.
All GND connections are connected together.

## Simulation
The circuit was designed and tested using Tinkercad Circuits.