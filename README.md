# Analog Synthesizer Voice – KiCad Schematic and PCB

*[Version française](README.fr.md)*

A complete analog synthesizer voice on one board: a **voltage-controlled oscillator** (triangle wave), an **ADSR envelope generator** and an **AD633 multiplier** used as a VCA, with a 5 V regulator for the logic. This is the KiCad redesign of the analog synthesizer built on breadboards at ENIB in 2020–2021 ([clavier_midi](https://github.com/Theodemo/clavier_midi)): the same circuits, drawn as one schematic and routed on a double-sided board with SMD parts. Started in November 2026; revision B in December 2026.

![3D view of the board](docs/img/pcb_3d.png)

## Circuit

![Schematic](docs/img/schematic.png)

**VCO** (input `J2`, CV). A TL074 stage (U4A) passes the control voltage with a gain of +1 or −1, chosen by a **2N7002** MOSFET. It feeds an integrator (U4B, 15 nF C0G), whose output ramps up or down. An inverting Schmitt trigger (U4C) watches the ramp and switches the MOSFET at each threshold, which reverses the ramp. The output is a triangle whose frequency is proportional to the control voltage: f ≈ Vc / (4 · R14 · C6 · Vth), with Vth = ±Vsat · R16/(R15+R16).

**ADSR** (input `J3`, GATE). The gate goes through an R1/R2 divider (÷3) clamped between 0 and 5 V by a BAT54S. Its rising edge, coupled by C1, triggers a **74HCT123** monostable (t ≈ 0.45 · R4 · C2 ≈ 100 ms, the attack time). A **74HCT238** decoder (A0 = gate, A1 = monostable) turns the current phase into one active line, and four **HEF4066** analog switches connect the matching resistor to the envelope capacitor C3 (470 nF, C0G or film):

| Decoder output | State | Resistor | Phase |
|---|---|---|---|
| Y3 | gate + monostable | R10 to VDD | attack |
| Y1 | gate only | R9 to the sustain level | decay, then sustain |
| Y2 | monostable only | R6 to GND | fast release (gate shorter than the attack) |
| Y0 | idle | R5 to GND | release |

The sustain level (R7/R8, ≈ 1.9 V) is buffered by U5B. The envelope is buffered by U4D, a JFET input, so the AD633 bias current no longer discharges C3. The divider is sized for gates of 6 V or more (12 V nominal); for 5 V gates, R2 has to be increased.

**VCA.** The **AD633** computes W = X1 · Y1 / 10 V (envelope × triangle, X2, Y2 and Z grounded). U5A buffers the output, which leaves through R17 (1 kΩ) to `J4`.

**Power.** `J1` (keyed JST-XH) brings VCC, GND and VSS (±12 to ±15 V). Each rail goes through an SS14 Schottky diode that blocks a reversed supply, with 10 µF of bulk capacitance. An **L78L05** (SOT-89) makes the 5 V logic supply (VDD). Every supply pin has its own 100 nF capacitor.

## PCB

90 × 60 mm, two layers, four M3 mounting holes.
- Inputs on the left edge (CV, GATE), output on the right edge (OUT), power on the top edge.
- Analog section at the top (VCO, VCA, buffers); logic at the bottom (monostable, decoder).
- Signals are routed on the top side. The bottom side is a ground plane with only a few short jumpers, and a ground pour on the top side is stitched to it.
- Power tracks are 0.4 mm (`Power` net class); signal tracks are 0.25 mm.
- Test points: TRI, ENV, GATE, VCC, VDD, VSS, GND.

The ERC and DRC are clean (0 errors, 0 warnings), with no difference between schematic and board.

## Revision B

Revision A, a direct port of the 2021 breadboard circuit, had several errors that would have kept the board from working:
- AD633 symbol with the wrong pinout, Z floating and X2 grounded through 25.5 MΩ;
- HEF4066 control (E) and signal (Y) pins swapped;
- attack resistor going to GND instead of VDD;
- monostable timing resistor connected to nothing;
- Schmitt trigger inputs swapped, so the VCO could not oscillate;
- floating CMOS inputs (including the monostable reset);
- no output connector, no decoupling;
- board not fully routed, with two shorting tracks.

Revision B fixes these errors and also brings in:
- component changes: TL081 ×5 → TL074H + TL072H, 74HCT138 + 74HCT04 → 74HCT238, LM7805 TO-220 → L78L05 SOT-89;
- E96 resistor values;
- C0G/film capacitors for the integrator and the envelope;
- new layout and routing.

## Simulations

`simulation/` holds the LTspice files used to size the circuit:
- `circuits/ADSR_S2P_2021_Final.asc`: the full ADSR from the 2021 project;
- `Shéma Test/`: test benches for the gate input adaptation (`Adaptation 1`, `Adaptation 2`), the charge of the envelope capacitor in each phase (`Ctrl0` to `Ctrl3`) and the AD633 multiplier (`multiplieur_02`);
- `models/`: models of the TL081, TL074, AD633, CD4066, 74HCT logic and voltage regulator.

The KiCad schematic assigns some pins differently from the 2021 simulations (decoder inputs, op-amp units) to shorten the routing; the function is the same.

## Status

Revision B passes ERC and DRC but has not been built or tested yet. Before ordering, it is worth re-simulating the VCO with the TL07xH models. The Schmitt thresholds depend on the op-amp output swing, so the Hz/V scale may move slightly.

## Repository layout

```
kicad/        KiCad 10 project: VCO.kicad_sch, VCO.kicad_pcb, VCO.kicad_sym (AD633 symbol)
simulation/   LTspice test benches, the 2021 ADSR and the component models
docs/img/     3D render of the board and schematic export
```

To regenerate the images (`pdftoppm` comes with Poppler):
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/VCO.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/VCO.kicad_sch
pdftoppm -png -r 145 -singlefile schematic.pdf docs/img/schematic
```
