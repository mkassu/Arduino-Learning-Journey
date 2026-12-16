Project 03: Push-Button Controlled LED

Project Overview

This project demonstrates how to control an LED using a pushbutton and an Arduino Mega 2560.

When the button is pressed, the LED turns ON. When the button is released, the LED turns OFF.

Hardware and Components

- Arduino Mega 2560
- 1 Pushbutton
- 1 LED
- 1 × 220Ω resistor
- Jumper wires

Pin Configuration

Component| Arduino Pin
Pushbutton| Digital Pin 2
LED| Digital Pin 8
Ground| GND

How It Works

The Arduino continuously reads the pushbutton state using "digitalRead()".

- Button released: HIGH
- Button pressed: LOW
- LED turns ON when the button is pressed.
- LED turns OFF when the button is released.

The project uses "INPUT_PULLUP", which activates the Arduino's internal pull-up resistor.

Code Used

const int BUTTON = 2;
const int LED = 8;

void setup() {
  pinMode(BUTTON, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  int buttonState = digitalRead(BUTTON);

  if (buttonState == LOW) {
    digitalWrite(LED, HIGH);
  } else {
    digitalWrite(LED, LOW);
  }
}

Concepts Learned

- Digital input and output
- Pushbutton operation
- INPUT_PULLUP
- digitalRead()
- Conditional statements (if/else)
- Variables and constants
- Basic embedded-system logic

Learning Outcome

I learned how to receive input from a physical control, process its state, and control an output based on a condition.

Project Status

Completed
