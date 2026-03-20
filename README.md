Car Black Box System

An embedded system project designed to record and monitor vehicle events such as speed, gear position, and time. The system efficiently logs critical data and allows retrieval for analysis.

🔹 Project Highlights

Live Data Display
Continuously displays real-time information like time, speed, and gear position on a CLCD.

Hardware Integration
Successfully interfaced multiple peripherals:

ADC for measuring speed input

DS1307 RTC (via I²C) for accurate time tracking

EEPROM for storing event data

UART for transferring logs

Matrix keypad for user interaction

Optimized Event Recording
Logs events only when RPM changes exceed ±5 units, reducing unnecessary writes and extending EEPROM lifespan.

Efficient Memory Handling
Implements circular buffer logic to store the latest 10 records without memory overflow.

User-Friendly Interface
Menu-driven system using a state machine approach to:

View logs

Download data

Clear memory

Adjust time

Serial Log Extraction
Enables downloading stored logs to a serial terminal via UART for further analysis.

🛠 Technologies & Concepts
🔸 Programming

Embedded C

Low-level (register-based) coding

🔸 Communication Protocols

I²C (RTC communication)

UART (serial data transfer)

🔸 Peripheral Interfacing

ADC configuration and calibration

RTC (DS1307) integration

CLCD interfacing

Matrix keypad handling

EEPROM read/write management

🔸 System Design Techniques

State machine-based architecture

Circular buffering for memory efficiency

Real-time embedded system design

💡 Key Takeaways

Experience integrating multiple peripherals into a single embedded system

Hands-on implementation of I²C and UART protocols

Improved understanding of EEPROM optimization techniques

Practical exposure to real-time monitoring system design
