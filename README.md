# Wireless Power Transmission

**Digital Logic Design (DLD) – Electronics Project**

## Project Overview
This project demonstrates the basic principle of wireless electrical energy transfer using **electromagnetic induction**. A transmitter coil produces a changing magnetic field, and a nearby receiver coil captures energy from that field. An LED on the receiver side provides a visible indication that electrical energy has been received.

## Objectives
- Demonstrate electromagnetic induction.
- Show energy transfer between two magnetically coupled coils.
- Identify the roles of the transmitter and receiver circuits.
- Connect the classroom demonstration to real-world wireless charging.

## Working Principle
1. A 9V battery supplies power to the transmitter circuit.
2. The BD139 transistor is used as a switching device in the transmitter driver/oscillator circuit.
3. Changing current in the transmitter coil creates a changing magnetic field.
4. The receiver coil picks up this field and an electrical voltage is induced.
5. The receiver circuit conditions the signal, and the LED indicates received energy.

The two coils are magnetically coupled; they are not connected to each other by a conducting wire.

## Components

### Transmitter
- 9V battery
- BD139 NPN transistor
- Copper coil
- Ceramic capacitors: 104 (100 nF), 471 (470 pF), 472 (4.7 nF)
- Diode

### Receiver
- Copper coil
- Diode
- Resistor
- Ceramic capacitor: 472 (4.7 nF)
- 10 pF capacitor
- LED

## Real-Life Applications
- Wireless charging pads for compatible smartphones
- Smartwatch charging
- Electric toothbrush charging
- Wireless charging systems for some electric vehicles

## Important Technical Note
The exact role of each capacitor and diode depends on the final circuit topology and component connections. Add the verified circuit schematic and actual measured values before treating this repository as final build documentation. This demonstration is **not** a certified smartphone charger. Do not connect a phone or rechargeable battery directly to the receiver output.

## Repository Contents
Suggested files to add:
- `Wireless_Power_Transmission_Project_Report.pdf`
- `Wireless_Power_Transmission_Components_and_Working.pdf`
- `Circuit-Diagram/` – verified schematic or Multisim screenshots
- `Project-Photos/` – photographs of the assembled project
- `Simulation/` – Multisim project files, if available

## Project Details
- **Course:** Digital Logic Design (DLD)
- **Project:** Wireless Power Transmission
- **Student(s):** Add names and enrollment numbers
- **Instructor:** Add instructor's name
- **Institution:** Add institution name

## Conclusion
The project illustrates how a changing magnetic field can transfer energy from a transmitter coil to a receiver coil without a direct electrical connection. It demonstrates the basic physical principle used in wireless charging technologies.
