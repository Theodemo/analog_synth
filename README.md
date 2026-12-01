# Analog Synthesizer – VCO, ADSR and VCA

*[Version française](README.fr.md)*

An analog synthesizer voice: a **voltage-controlled oscillator** (triangle wave), an **ADSR envelope generator** and an **AD633 multiplier** used as a VCA. The project has two stages:
- **2020–2021, ENIB, on breadboards.** This was a first-year electronics team project. The VCO came in semester 1, the ADSR and the VCA in semester 2. The voice was played from a MIDI keyboard through an MCV4 MIDI-to-CV converter. The circuits were sized with spreadsheets and LTspice, then built and measured on breadboards.
- **2026, KiCad, on a PCB.** The same circuits are drawn as one schematic and routed on a double-sided SMD board. Revision B fixes the errors of the first port and brings the design up to current practice.

![3D view of the board](docs/img/pcb_3d.png)

## Circuit (board revision B)

![Schematic](docs/img/schematic.png)

**VCO** (input `J2`, CV). A TL074 stage (U4A) passes the control voltage with a gain of +1 or −1, chosen by a **2N7002** MOSFET. It feeds an integrator (U4B, 15 nF C0G), whose output ramps up or down. An inverting Schmitt trigger (U4C) watches the ramp and switches the MOSFET at each threshold, which reverses the ramp. The output is a triangle whose frequency is proportional to the control voltage: f ≈ Vc / (4 · R14 · C6 · Vth), with Vth = ±Vsat · R16/(R15+R16).

**ADSR** (input `J3`, GATE). The gate goes through an R1/R2 divider (÷3) clamped between 0 and 5 V by a BAT54S. Its rising edge, coupled by C1, triggers a **74HCT123** monostable (t ≈ 0.45 · R4 · C2 ≈ 100 ms, the attack time). A **74HCT238** decoder (A0 = gate, A1 = monostable) turns the current phase into one active line, and four **HEF4066** analog switches connect the matching resistor to the envelope capacitor C3 (470 nF, C0G or film):

| Decoder output | State | Resistor | Phase |
|---|---|---|---|
| Y3 | gate + monostable | R10 to VDD | attack |
| Y1 | gate only | R9 to the sustain level | decay, then sustain |
| Y2 | monostable only | R6 to GND | fast release (gate shorter than the attack) |
| Y0 | idle | R5 to GND | release |

The sustain level (R7/R8, ≈ 1.9 V) is buffered by U5B. The envelope is buffered by U4D, a JFET input, so the AD633 bias current does not discharge C3. The divider is sized for gates of 6 V or more (the MCV4 gives 9 to 12 V); for 5 V gates, R2 has to be increased.

**VCA.** The **AD633** computes W = X1 · Y1 / 10 V (envelope × triangle; X2, Y2 and Z grounded). U5A buffers the output, which leaves through R17 (1 kΩ) to `J4`.

**Power.** `J1` (keyed JST-XH) brings VCC, GND and VSS (±12 to ±15 V). Each rail goes through an SS14 Schottky diode that blocks a reversed supply, with 10 µF of bulk capacitance. An **L78L05** (SOT-89) makes the 5 V logic supply (VDD). Every supply pin has its own 100 nF capacitor.

## PCB

90 × 60 mm, two layers, four M3 mounting holes.
- Inputs on the left edge (CV, GATE), output on the right edge (OUT), power on the top edge.
- Analog section at the top (VCO, VCA, buffers); logic at the bottom (monostable, decoder).
- Signals are routed on the top side. The bottom side is a ground plane with only a few short jumpers, and a ground pour on the top side is stitched to it.
- Power tracks are 0.4 mm (`Power` net class); signal tracks are 0.25 mm.
- Test points: TRI, ENV, GATE, VCC, VDD, VSS, GND.

The ERC and DRC are clean (0 errors, 0 warnings), with no difference between schematic and board.

Revision A, a direct port of the breadboard circuit, had errors that would have kept the board from working:
- AD633 symbol with the wrong pinout;
- HEF4066 control and signal pins swapped;
- attack and monostable timing resistors not tied to VDD;
- Schmitt trigger inputs swapped;
- floating CMOS inputs;
- no output connector and no decoupling.

Revision B fixes them and also moves to TL074H/TL072H op-amps, a 74HCT238 decoder (in place of the 74HCT138 and 74HCT04), an L78L05 regulator, E96 resistor values and C0G/film timing capacitors.

## 2020–2021 breadboard version

Main points of the specification:
- **VCO (semester 1):** symmetric triangle with zero mean, 10 V peak to peak, at the frequency of the note played (CV output of the MCV4, Hz/V mode). Imposed parts: C = 15 nF, R = 82 kΩ, TL081 op-amps on ±13 V.
- **ADSR (semester 2):**
  - attack 100 ms, then decay 100 ms down to a 2 V sustain level;
  - release adjustable from 250 to 400 ms;
  - 9 to 12 V gate from the MCV4;
  - ±15 V for the analog part, regulated 5 V for the HCT logic;
  - envelope built with a 74HCT138 decoder, HEF4066 switches and control voltages.

**ADSR control logic.** Two control signals derived from the gate drive the 74HCT138 decoder. Through 74HCT04 inverters, the decoder closes one of the four HEF4066 switches (Ctrl0 to Ctrl3), which sets how the envelope capacitor charges or discharges in each phase.

![ADSR logic wiring](docs/img/2021_adsr_logic.png)

**LTspice simulations** of the envelope phases:

| Attack (AT = 100 ms) | Decay to sustain | Release | Reset |
|---|---|---|---|
| ![Attack](docs/img/2021_sim_attack.png) | ![Decay](docs/img/2021_sim_decay_sustain.png) | ![Release](docs/img/2021_sim_release.png) | ![Reset](docs/img/2021_sim_reset.png) |

The technical reports (`docs/2021/Rapport_VCO.pdf`, `Rapport_ADSR.pdf`) detail the sizing and the measurements. The spreadsheets (`Tableur_VCO.ods`, `Tableur_ADSR.ods`) recompute the component values from the specification.

## Simulations

`simulation/` holds the LTspice files:
- `circuits/Ensemble_VCO.asc`: the complete VCO of 2020;
- `circuits/ADSR_S2P_2021_Final.asc`: the complete ADSR of 2021;
- `tests/`: test benches for the gate input adaptation (`Adaptation 1`, `Adaptation 2`), the charge of the envelope capacitor in each phase (`Ctrl0` to `Ctrl3`) and the AD633 multiplier (`multiplieur_02`);
- `models/`: models of the TL081, TL074, AD633, CD4066, 74HCT logic and voltage regulator.

The `.raw` and `.log` results are not versioned: running a simulation regenerates them. The KiCad schematic assigns some pins differently from these simulations (decoder inputs, op-amp units, AD633 inputs) to shorten the routing; the function is the same.

## Status

The 2021 synthesizer worked on breadboards. Board revision B passes ERC and DRC but has not been built or tested yet. Before ordering, it is worth re-simulating the VCO with the TL07xH models. The Schmitt thresholds depend on the op-amp output swing, so the Hz/V scale may move slightly.

## Repository layout

```
kicad/            KiCad 10 project (revision B): analog_synth.kicad_sch, .kicad_pcb, .kicad_sym (AD633 symbol)
simulation/       LTspice: circuits/, tests/, models/
docs/img/         board render, schematic, 2021 figures
docs/2021/        2021 reports, sizing spreadsheets, project subject and specification
docs/datasheets/  component and equipment datasheets (op-amps, logic, AD633, MCV4, keyboard)
```

To regenerate the images (`pdftoppm` comes with Poppler):
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/analog_synth.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/analog_synth.kicad_sch
pdftoppm -png -r 145 -singlefile schematic.pdf docs/img/schematic
```

## Authors

2020–2021: team project for the first-year electronics course at ENIB. 2026: KiCad redesign. Educational project.
