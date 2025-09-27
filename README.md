# Ex-No-02---Design-Implementation-of-Full-Custom-2-1-MUX-using-Cadence-EDA-Tools.
# Muthamil Arasu V
# 212223060175
## Aim
The aim is to design and simulate a full custom 2:1 multiplexer (MUX) using Cadence EDA tools, ensuring accurate logic operation through waveform analysis and verification.

## Tools Required
Cadence EDA Suite
Virtuoso Schematic Editor (for circuit design)
Spectre Simulator (for circuit simulation)
Process Design Kit (PDK)
CMOS technology library (e.g., 180nm, 45nm node)
Computer System
Minimum 4GB RAM and a multi-core processor
## Procedure
1. Launch Cadence Virtuoso Environment
Open the Cadence Virtuoso tool and set up the working library.
Create a new schematic cell view for the 2:1 MUX design.
2. Schematic Design
Select NMOS and PMOS transistors from the library.
Implement the following logic equation for the 2:1 MUX output:
Y = (A · S′) + (B · S)
Connect the respective transistors to form the desired logic.
Assign input voltage sources for control signal (S) and data inputs (A and B).
3. Simulation
Verify the schematic design for connection errors.
Launch the Analog Design Environment (ADE).
Configure transient analysis to observe switching behavior.
Set simulation parameters such as voltage levels, sweep range, and step size.
Use Spectre simulator to perform the analysis.
4. Waveform Analysis
Observe the output waveform to ensure correct MUX functionality.
Confirm that the output reflects the selected input (A or B) based on the control signal (S).
## Circuit Diagram
1. 2:1 MUX USING CMOS
 <img width="850" height="569" alt="image" src="https://github.com/user-attachments/assets/d64e8c12-71e0-4345-880e-adc7b387a22f" />
2. Schematic of Full Custom 2:1 MUX
 <img width="1919" height="1077" alt="Screenshot 2025-09-27 092350" src="https://github.com/user-attachments/assets/74552b61-053e-4480-8d4d-1f95e21b7094" />
## Output
1. Transient Analysis Output
    <img width="1919" height="1076" alt="Screenshot 2025-09-27 092900" src="https://github.com/user-attachments/assets/7663f333-298a-4576-b5e9-5d7ffb00c35a" />
 
## Results
Successfully designed the full custom 2:1 MUX schematic using Cadence EDA tools.
The simulation results verified the correct MUX functionality, where the output accurately followed the selected input based on the control signal.
The waveform analysis demonstrated proper switching behavior for different control signal states.
