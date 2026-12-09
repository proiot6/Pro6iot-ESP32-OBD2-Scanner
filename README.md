# Pro6iot-ESP32-OBD2-Scanner
PRO6 Projects – ESP32 Firmware and DIY Electronics
🚗 PRO6 Wireless OBD-II Live Car Dashboard
ESP32 + GC9A01 Round TFT Display + Bluetooth LE
Developed by PRO6 / PROIOTLAB

Turn your vehicle into a smart digital dashboard with this DIY wireless OBD-II project.

This project uses an ESP32 development board, a round TFT display and a Bluetooth Low Energy (BLE) OBD-II adapter to display live vehicle information.

🔥 Project Features
Wireless OBD-II communication through BLE
Live Engine RPM monitoring
Engine Coolant Temperature
Intake Air Temperature (IAT)
Manifold Absolute Pressure (MAP)
Turbo Boost Pressure (where supported)
Vehicle Battery Voltage
Diagnostic Trouble Code (DTC) reading
Round TFT digital dashboard interface
Automotive data visualization
Available parameters depend on vehicle ECU support and the OBD-II adapter.

🛠️ Hardware Required
ESP32 Development Board
GC9A01 Round TFT Display (1.28-inch)
BLE-compatible OBD-II adapter
Jumper wires
USB power supply for ESP32
🔌 Wiring Connections
ESP32 to GC9A01 Round TFT
GC9A01 Display

ESP32

VCC

3.3V

GND

GND

SCK

SPI Clock GPIO

MOSI

SPI MOSI GPIO

MISO

SPI MISO GPIO (if required)

CS

Chip Select GPIO

DC

Data/Command GPIO

RST

Reset GPIO

Important: Use the exact GPIO assignments defined in the supplied Arduino firmware. Check your board configuration before connecting the display.

OBD-II Wireless Connection
Locate your vehicle’s OBD-II diagnostic port.
Connect the BLE OBD-II adapter.
Power up the ESP32.
Establish the BLE connection according to the firmware instructions.
View supported live vehicle parameters on the round TFT display.
No direct data wiring between the OBD-II adapter and ESP32 is required.

💻 Firmware Installation
Download PRO6_IOT_OBD_CLASSIC_BLE_FULL.ino from this repository.
Open Arduino IDE.
Install the libraries required by the firmware.
Select the correct ESP32 board and port.
Upload the firmware.
Connect the TFT display and BLE OBD-II adapter.
📊 Live Dashboard Parameters
Parameter

Description

RPM

Engine speed

Coolant

Engine coolant temperature

IAT

Intake air temperature

MAP

Manifold absolute pressure

Boost

Calculated/available boost pressure

Voltage

Vehicle battery voltage

Actual availability depends on the vehicle and its supported OBD-II parameters.

⚠️ Important Notes
Not every vehicle supports every OBD-II parameter.
Use a compatible BLE OBD-II adapter.
Verify TFT wiring before powering the ESP32.
Do not operate the display or configure the device while driving.
This project is intended for educational and DIY automotive electronics purposes.
📺 PROIOTLAB
More DIY electronics, ESP32 projects, automotive electronics and smart dashboard builds.

YouTube: https://www.youtube.com/@proiotlab

GitHub: https://github.com/proiot6

© 2026 PRO6 PROJECTS | PROIOTLAB
