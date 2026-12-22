# Chloro-guard-
Chloro-Guard
Chloride-selective smart diverter and auto-blending system, built for the FUSION 24-hour hardware hackathon at KPRIET.
Problem
Chloride levels in tank water go unchecked.
How it works
Ag/AgCl electrode → LM358 buffer → ESP32 → MG996R valve + OLED. Above 250 ppm, tank water is blended with fresh water.
Hardware and wiring
Part
ESP32 pin
LM358 output
GPIO34
MG996R signal
GPIO18
OLED SDA / SCL
GPIO21 / GPIO22
A reference electrode is needed alongside the Ag/AgCl sensing electrode.
GPIO34 must never exceed 3.3 V.
Power the servo from a separate 5 V supply and join all grounds.
Run
Install Arduino IDE and the ESP32 board package.
Install libraries: ESP32Servo, Adafruit SSD1306, Adafruit GFX.
Open chloro_guard/chloro_guard.ino, select your board and upload.
Open Serial Monitor at 115200.
Calibration
100 ppm chloride: 0.165 g NaCl made up to 1 L with distilled water.
1000 ppm chloride: 1.65 g NaCl made up to 1 L.
Dip the probe in each, note the mV, and enter both in config.h.
Limitations
Prototype only. Not certified for drinking-water safety testing.
