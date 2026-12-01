# Analog Synthesizer Voice – KiCad Schematic and PCB

*[Version française](README.fr.md)*

A complete analog synthesizer voice on one board: a **voltage-controlled oscillator** (triangle wave), an **ADSR envelope generator** and an **AD633 multiplier** used as a VCA, powered through a 7805 regulator. This is the KiCad redesign of the analog synthesizer built on breadboards at ENIB in 2020–2021 ([clavier_midi](https://github.com/Theodemo/clavier_midi)): the same circuits, drawn as one schematic and routed on a double-sided board with SMD parts. Started in November 2026.

![3D view of the board](docs/img/pcb_3d.png)

## Circuit

![Schematic](docs/img/schematic.png)

**VCO** (`V_C1` input). A TL081 stage passes the control voltage with a gain of +1 or −1, chosen by a **2N7002** MOSFET. It feeds a TL081 integrator (15 nF), whose output ramps up or down. A TL081 Schmitt trigger watches the ramp and switches the MOSFET at each threshold, which reverses the ramp. The output is a triangle whose frequency is proportional to the control voltage.

**ADSR** (`V_GATE1` input). The gate edge, shaped by a diode clamp and a 470 nF coupling capacitor, triggers a **74HCT123** monostable. A **74HCT138** decoder turns the current phase into one active line, and four **HEF4066** analog switches connect the matching resistor to the 470 nF envelope capacitor: one resistor per phase (attack, decay, sustain, release), so each phase has its own time constant. A TL081 follower with a divider sets the sustain level.

**VCA.** The **AD633** multiplies the oscillator by the envelope, and a TL081 buffers the output.

**Power.** Connector `J1` brings VCC, GND and VSS; a **LM7805** makes the 5 V logic supply.

## Simulations

`simulation/` holds the LTspice files used to size the circuit:
- `circuits/ADSR_S2P_2021_Final.asc`: the full ADSR from the 2021 project;
- `Shéma Test/`: test benches for the gate input adaptation (`Adaptation 1`, `Adaptation 2`), the charge of the envelope capacitor in each phase (`Ctrl0` to `Ctrl3`) and the AD633 multiplier (`multiplieur_02`);
- `models/`: models of the TL081, TL074, AD633, CD4066, 74HCT logic and voltage regulator.

## Status

The schematic is complete and the board is placed and routed (41 footprints). The resistor values are the exact values from the sizing; they still have to be rounded to a standard series before the board is ordered.

## Repository layout

```
kicad/        KiCad 10 project: VCO.kicad_sch, VCO.kicad_pcb
simulation/   LTspice test benches, the 2021 ADSR and the component models
docs/img/     3D render of the board and schematic export
```

To regenerate the images:
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/VCO.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/VCO.kicad_sch
```
