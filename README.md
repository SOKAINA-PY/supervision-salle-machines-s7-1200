# Ship Engine Room Automation and Supervision

Project completed during an application internship at **SOREMAR Agadir** (July 2026).

## Project Objective
Design and simulate a complete automation, control, and supervision (SCADA/HMI) system for a ship's engine room, in compliance with maritime safety standards.

## Technologies & Tools Used
* **Programmable Logic Controller (PLC):** Siemens SIMATIC S7-1200
* **Human-Machine Interface (HMI):** Siemens KTP700 Basic PN
* **Engineering Environment:** TIA Portal V16 (PLCSIM & WinCC Runtime Simulator)
* **Electrical Schematics:** QElectroTech

## Repository Structure
* `01_Programme_PLC_HMI/` : Complete TIA Portal project (logic blocks, alarm management, HMI screens).
* `02_Schemas_Electriques/` : Power and control schematics (`.qet` source files and `.pdf` exports).
* `03_Documentation/` : Technical report detailing architecture, sizing, and simulation tests.

## Key Features
* Sensor acquisition and actuator control (main engine, pumps, auxiliaries).
* Real-time supervision via HMI with dynamic mimics.
* Prioritized fault and critical alarm management.
* Full validation through simulation under S7-PLCSIM V16.
