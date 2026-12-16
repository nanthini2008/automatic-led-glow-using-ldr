Automatic Light Control Using LDR Sensor

Aim

To develop an automatic light control system using an LDR sensor and Arduino Uno.

Components Required

- Arduino Uno
- LDR Sensor
- 10kΩ Resistor
- 220Ω Resistor
- LED
- Connecting Wires

Circuit Connections

- LDR one terminal – 5V
- LDR other terminal – A0
- 10kΩ resistor – A0 to GND
- Arduino D9 – 220Ω resistor – LED positive terminal
- LED negative terminal – GND

Working Principle

The LDR senses the surrounding light intensity and sends an analog value to the Arduino.

- If the sensor value is below 500, the LED turns ON.
- If the sensor value is 500 or above, the LED turns OFF.

Applications

- Automatic street lights
- Smart lighting systems
- Energy-saving lighting
