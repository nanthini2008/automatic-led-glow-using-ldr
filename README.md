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

Circuit Connections<img width="1600" height="851" alt="off" src="https://github.com/user-attachments/assets/5c6257cc-79e1-4c0d-bcb0-8c3c591277cb" />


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
## Project Images

### Circuit Connection
![Circuit](circuit.jpeg)

### Light OFF Condition
![Light OFF](off.jpeg)

### Light ON Condition
![Light ON](on.jpeg)
