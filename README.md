# Resettable DC Electronic Fuse (Proteus Simulation)

A resettable DC short circuit protection circuit. A push button latches an
IRFZ44N MOSFET on to power the load, and a toroidal inductor with a PC817
optocoupler turns the MOSFET off when a hard short occurs. The circuit idea
was found online and is simulated in Proteus.

## Features
- Fast shutoff on a hard short circuit
- Resettable with a push button, no fuse to replace
- Latches on after the button is released
- Current sensing with a toroidal inductor, coupled to the MOSFET gate
  through an optocoupler

## Possible Uses
- Protecting low-voltage DC loads from short circuits
- A resettable alternative to replacing a blown fuse

## Components
- IRFZ44N N-channel MOSFET
- PC817 optocoupler
- Toroidal inductor (22 uH for real hardware)
- 100 nF gate-source capacitor (C1, added for the simulation)
- 1N4007 diode (protects the optocoupler LED)
- Push button
- 12V load

In Proteus, the toroidal inductor is modeled with a TRAN-2P2S transformer.

## Software
- Proteus v8.10
- KiCad 7.0

## How It Works
1. Tapping the push button charges the MOSFET gate (C1 in the simulation) to
   12V, which turns the MOSFET on and powers the load. The charge holds the
   circuit latched on.
2. The ground wire of the load passes through the toroidal inductor.
3. During a short circuit, the sudden surge in current (di/dt) makes the
   inductor produce a voltage spike.
4. The spike lights the LED inside the PC817. The other side of the
   optocoupler is connected to the MOSFET gate, so it pulls the gate to 0V
   and turns the MOSFET off, cutting power to the load.
5. A reverse 1N4007 diode across the PC817 LED (pins 1 and 2) protects it from
   negative flyback voltage spikes when the current cuts off.
6. Tapping the button again resets the circuit.

## Changes Made for the Proteus Simulation
Proteus cannot pass a wire through an inductor, so the toroidal inductor is
replaced by a transformer in the simulation. A few other changes were also
needed:
- **Toroidal inductor modeled as a transformer (TRAN-2P2S):** the load current
  flows through the primary and the secondary drives the PC817 LED, which
  behaves like the toroidal inductor in the original circuit.
- **Added a 100 nF gate-source capacitor (C1):** stops Proteus's instant
  power-on spike from falsely turning on the floating MOSFET gate at startup,
  while still holding enough charge to latch the circuit on.
- **Grounded the transformer secondary (AC2 to GND):** lets the Proteus SPICE
  solver resolve the isolated winding.
- **Connected the PC817 emitter (pin 3) to the MOSFET source instead of
  ground:** so it fully discharges C1 during a fault.
- **Increased the push button off-resistance to 100 G-ohm:** stops Proteus's
  default switch leakage from slowly recharging C1 and turning the load back on
  after it trips.

## Reference Circuit
<p align="center">
<img width="40%" alt="SCP_Circuit" src="https://github.com/user-attachments/assets/4f745875-a56a-4f7b-9972-7376f2a01dff" />
</p>

## Screenshots
<p align="center">
<img width="620" height="432" alt="image" src="https://github.com/user-attachments/assets/69034d0c-eaf0-488f-88f9-0a1354559157" />
</p>

## PCB Design
A simple, small PCB designed in KiCad.
- Board size: 23.4 mm x 59.4 mm
- Single layer, using only the bottom layer with a filled ground zone
- Thicker traces on the drain and source sides for the load current
- Two mounting holes for an 18AWG wire, soldered in as a jumper that passes
  through the toroidal inductor
- Designed for 12V and for home fabrication with 1 oz copper

<p align="center">
<img width="80.1%" alt="image" src="https://github.com/user-attachments/assets/974600ca-bce1-4ad8-bda1-b38be0ddb374" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/d0a3c428-29a5-4342-b1f1-8bb7235b6f02" />
</p>



## Repository Contents
- `SCP_Circuit.pdsprj` - Proteus project file
- `SCP_Circuit.kicad_pro`, `SCP_Circuit.kicad_sch`, `SCP_Circuit.kicad_pcb` - KiCad 7.0 project
- `SCP_Circuit`.pdf - plot of the PCB layout

**Note:** The circuit works in theory and in the Proteus simulation. Real-life
testing is pending. The circuit idea comes from an online video; the Proteus model and the changes above are the author's own work.

## Project Status
- [x] Proteus simulation
- [x] PCB design
- [ ] Real-life testing

## Author
Zain Rizwan - Electrical Engineer<br>
Personal Experimental Project (2026)
