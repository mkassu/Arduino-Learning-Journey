# Project 04: Two Pushbuttons Controlling Two LEDs

## Overview
A digital input and output control system developed using Arduino Mega 2560. The system uses two independent pushbuttons to control two separate LEDs through digital input detection and conditional logic.

## Board
Arduino Mega 2560

## Components
- 1 Arduino Mega 2560
- 2 Pushbuttons
- 1 Red LED
- 1 Green LED
- 2 x 220 ohm resistors
- Jumper wires

## Pin Configuration
- Button 1: Digital Pin 2
- Button 2: Digital Pin 3
- Red LED: Digital Pin 8
- Green LED: Digital Pin 9
- Both button ground connections: GND
- Both LED cathodes: GND

## How It Works
1. Arduino initializes both pushbuttons using INPUT_PULLUP.
2. The system continuously reads both button states.
3. When Button 1 is pressed, the Red LED turns ON.
4. When Button 1 is released, the Red LED turns OFF.
5. When Button 2 is pressed, the Green LED turns ON.
6. When Button 2 is released, the Green LED turns OFF.
7. Both buttons operate independently.
8. The process repeats continuously inside loop().

## Programming Concepts
- const int
- pinMode()
- INPUT_PULLUP
- digitalRead()
- digitalWrite()
- HIGH and LOW
- if/else statements
- Multiple digital inputs
- Multiple digital outputs
- Variables
- setup() and loop()

## What I Learned
- Configuring multiple digital input pins
- Controlling multiple output devices
- Reading independent button states
- Understanding active-low input logic
- Using multiple conditional statements
- Building input-processing-output systems
- Connecting multiple components to Arduino Mega 2560

## Challenges
Understanding how to configure and read two independent pushbuttons while ensuring that each button controls only its assigned LED.

## Result
Successfully simulated a two-button, two-LED control system using Arduino Mega 2560. Each pushbutton independently controls its corresponding LED.

## Status
Completed

