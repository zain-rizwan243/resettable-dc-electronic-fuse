# Resettable DC Electronic Fuse (Proteus Simulation)

A fast-acting, resettable DC short circuit protection circuit. A push button
latches an IRFZ44N MOSFET on to power the load, and a toroidal current-sense
transformer with a PC817 optocoupler shuts the MOSFET off the moment a hard
short occurs. The circuit idea was found online and is simulated in Proteus.

## Features
- Fast shutoff on a hard short circuit
- Resettable with a momentary push button, no fuse to replace
- Latches on after the button is released
- Current sensing with a toroidal transformer, with the sensing side isolated
  from the gate drive by an optocoupler

## Possible Uses
- Learning how a resettable electronic fuse works
- Testing current-sense and latching ideas in simulation

## Components
- IRFZ44N N-channel MOSFET
- PC817 optocoupler
- Toroidal current-sense transformer (modeled as TRAN-2P2S, 10 uH primary / 1 mH secondary)
- 100 nF gate-source capacitor (C1)
- 1N4148 diode (protects the optocoupler LED)
- Momentary push button
- 12V load

## Software
- Proteus v8.10

## How It Works
1. Tapping the push button charges C1 to 12V, which turns the MOSFET on and
   powers the load. C1 holds the charge, so the circuit stays latched on.
2. The ground wire of the load passes through the primary of the toroidal
   transformer.
3. During a short circuit, the sudden current surge (di/dt) through the
   primary induces a voltage pulse on the secondary.
4. The pulse lights the LED inside the PC817, which discharges C1 to 0V and
   turns the MOSFET off, cutting power to the load.
5. A reverse 1N4148 diode across the PC817 LED (pins 1 and 2) protects it from
   negative flyback voltage spikes when the current cuts off.
6. Tapping the button again resets the circuit.

## Changes Made for the Proteus Simulation
Proteus cannot pass a wire through an inductor, so the toroidal inductor is
modeled as a transformer. A few other changes were needed for the simulation
to run correctly:
- **Toroidal inductor modeled as a transformer (TRAN-2P2S):** the load current
  flows through the primary and the secondary drives the PC817 LED, which
  behaves like the toroid in the original circuit. In real hardware, a 22 uH
  toroidal inductor can be used.
- **Added a 100 nF gate-source capacitor (C1):** stops Proteus's instant
  power-on spike from falsely turning on the floating MOSFET gate at startup,
  while still holding enough charge to latch the circuit on.
- **Grounded the transformer secondary (AC2 to GND):** lets the Proteus SPICE
  solver resolve the isolated winding.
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

## Repository Contents
- `SCP_Circuit.pdsprj` - Proteus project file

**Note:** The circuit works in theory and in the Proteus simulation. Real-life
testing is pending. The circuit idea comes from an online video (Facebook
reel); the Proteus model and the changes above are the author's own work.

## Project Status
- [x] Proteus simulation
- [ ] PCB design
- [ ] Real-life testing

## Author
Zain Rizwan - Electrical Engineer
Personal Experimental Project (2026)
