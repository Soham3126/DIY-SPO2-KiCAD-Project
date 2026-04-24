DIY Pulse Oximeter & Heart Rate Monitor (SpO2):-
Project Overview:
This project is an open-source medical instrumentation system designed to monitor blood oxygen saturation (SpO2) and heart rate. It utilizes a MAX30102 high-sensitivity pulse oximetry sensor integrated with a microcontroller to perform real-time Photoplethysmogram (PPG) signal acquisition. The design focuses on transitioning from a breadboard prototype to a professional-grade PCB layout using KiCad.

Technical Specifications:
The system is built around the MAX30102 sensor, which communicates via the I2C protocol. The hardware was designed in KiCad 10.0 with a focus on signal integrity, proper trace width, and compact component placement. It is designed to be low-power and portable, making it suitable for wearable health-monitoring prototypes.

The Science Behind the Design:
The device operates on the principle of Pulse Oximetry, measuring the differential absorption of Red (660nm) and Infrared (880nm) light by oxygenated and deoxygenated hemoglobin. The SpO2 percentage is calculated using the Ratio of Ratios formula, which compares the AC and DC components of both light wavelengths to determine oxygen saturation levels in the blood.

Repository Content and Structure:
The repository is organized into two main directories. The Hardware folder contains all the design files necessary to view or modify the project, including the KiCad project file, the schematic design, and the PCB layout. It also includes the custom footprint library used for the sensor and a zipped folder of Gerber files ready for manufacturing. A PDF version of the schematic is provided for quick viewing without needing KiCad installed. The Media folder contains visual documentation, including a 3D render of the final PCB design.

How to Use:
To utilize this project, you can open the hardware files in KiCad to study the routing or modify the design. If you wish to manufacture the board, use the provided gerbers.zip file with any standard PCB fabrication service. Once the board is assembled, it can be interfaced with an Arduino or ESP32 using standard MAX30102 libraries for data extraction.

Future Improvements:
Planned updates for this project include the implementation of a digital Bandpass Filter to reduce noise caused by motion artifacts and the integration of a Bluetooth module for wireless data logging to a mobile application.

Disclaimer:
This project is intended for educational and research purposes only. It is not a certified medical device and should not be used for clinical diagnosis or life-critical applications.
