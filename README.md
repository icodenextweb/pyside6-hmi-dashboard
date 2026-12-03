# pyside6-hmi-dashboard
A high-performance Human Machine Interface (HMI) built with PySide6 and Python, featuring asynchronous state management.


#Note :-
The source code for this project is strictly confidential under a Non-Disclosure Agreement (NDA) for a private client. 
This repository serves as an architectural overview and case study of the system I developed.


#Tech Stack & Tools:-
*Core Language: Python 3
*UI Framework:  PySide6 
*Data Processing: openpyxl, datetime, CSV data logging
*Hardware Integration: Serial connections `pyserial` concept via `connection.py`
*Architecture: Multi-threading `QThread`, Asynchronous execution, Signal event handling
*Environment: Virtual Environments `venv`, Windows Taskbar integration `ctypes`


#System Interface:-
1.Industrial HMI Dashboard for Steam Sterilizer Application showing real-time Chamber and Jacket metrics:-
<img width="1897" height="1000" alt="hmi3" src="https://github.com/user-attachments/assets/da963f18-e54c-4e16-9f5b-df857a319bf7" />


2.Hardware Connection Module managing dynamic COM ports and Serial Baud Rates:-
<img width="1917" height="1012" alt="hmi-1" src="https://github.com/user-attachments/assets/aa8d6745-5064-486a-8f61-ad14eae4b823" />

3.Automated Data Logging & Packet Diagnostics Report with Byte-level Decimal decoding and Checksum validation:-
<img width="1832" height="207" alt="data" src="https://github.com/user-attachments/assets/e0cfadeb-68ce-470c-bbe1-fe2abb9675e6" />


#Engineering Challenges Solved:- 
1. Eliminating UI Freezing
*The Problem:  Running heavy tasks—like loading large Excel files and waiting for serial data from hardware on the main thread caused the application window to freeze.
*The Solution: Architected a robust multi-threaded system.
               I isolated the Excel parsing logic into a dedicated `QThread` and decoupled the hardware communication into a separate `PLCWorker` thread.
               The main thread is strictly reserved for UI rendering.

2. Safe State Management & Cross Thread Communication:- 
*The Problem:  Background threads cannot directly update GUI elements without causing fatal crashes.
*The Solution: Implemented PySide6's strict Signal and Slot mechanism.
               For example, when the `QThread` finishes parsing operator names, it emits a signal `Finished Reading` carrying the payload,
               which safely triggers a slot on the main thread to update the UI.

3. Hardware/Software Integration & Resilience:-
Built a resilient serial connection pipeline that monitors active COM ports dynamically using a `QTimer`.
The system automatically handles hardware disconnections by pausing the session, safely halting background workers, and cleanly resuming once the hardware port is re-established.

#My Role and Responsibilities:- 
As the primary developer, I engineered the end-to-end architecture. 
I designed the threading model to prevent UI locks, integrated third-party libraries like `openpyxl` for data management, 
managed hardware connections, and successfully delivered a highly responsive, production-ready desktop application.

