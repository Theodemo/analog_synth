# Voix de synthétiseur analogique – schéma et PCB KiCad

*[English version](README.md)*

Une voix de synthétiseur analogique complète sur une seule carte : un **oscillateur commandé en tension** (signal triangulaire), un **générateur d'enveloppe ADSR** et un **multiplieur AD633** utilisé comme VCA, alimentés à travers un régulateur 7805. C'est la reprise sous KiCad du synthétiseur analogique monté sur plaques d'essai à l'ENIB en 2020–2021 ([clavier_midi](https://github.com/Theodemo/clavier_midi)) : les mêmes circuits, regroupés dans un seul schéma et routés sur une carte double face avec des composants CMS. Commencé en novembre 2026.

![Vue 3D de la carte](docs/img/pcb_3d.png)

## Circuit

![Schéma](docs/img/schematic.png)

**VCO** (entrée `V_C1`). Un étage TL081 transmet la tension de commande avec un gain de +1 ou −1, choisi par un MOSFET **2N7002**. Il attaque un intégrateur TL081 (15 nF), dont la sortie monte ou descend en rampe. Un trigger de Schmitt TL081 surveille la rampe et commute le MOSFET à chaque seuil, ce qui inverse la rampe. La sortie est un triangle dont la fréquence est proportionnelle à la tension de commande.

**ADSR** (entrée `V_GATE1`). Le front du gate, mis en forme par un écrêtage à diode et un condensateur de liaison de 470 nF, déclenche un monostable **74HCT123**. Un décodeur **74HCT138** transforme la phase en cours en une seule ligne active, et quatre interrupteurs analogiques **HEF4066** relient la résistance correspondante au condensateur d'enveloppe de 470 nF : une résistance par phase (attaque, déclin, maintien, relâchement), donc une constante de temps propre à chaque phase. Un suiveur TL081 avec un pont diviseur fixe le niveau de maintien.

**VCA.** L'**AD633** multiplie l'oscillateur par l'enveloppe, et un TL081 sert de tampon en sortie.

**Alimentation.** Le connecteur `J1` amène VCC, GND et VSS ; un **LM7805** fournit le 5 V de la logique.

## Simulations

`simulation/` contient les fichiers LTspice qui ont servi au dimensionnement :
- `circuits/ADSR_S2P_2021_Final.asc` : l'ADSR complet du projet de 2021 ;
- `Shéma Test/` : bancs de test de l'adaptation de l'entrée gate (`Adaptation 1`, `Adaptation 2`), de la charge du condensateur d'enveloppe dans chaque phase (`Ctrl0` à `Ctrl3`) et du multiplieur AD633 (`multiplieur_02`) ;
- `models/` : modèles du TL081, du TL074, de l'AD633, du CD4066, de la logique 74HCT et du régulateur.

## État

Le schéma est complet et la carte est placée et routée (41 empreintes). Les résistances ont les valeurs exactes issues du dimensionnement ; il reste à les arrondir à une série normalisée avant de commander la carte.

## Organisation du dépôt

```
kicad/        projet KiCad 10 : VCO.kicad_sch, VCO.kicad_pcb
simulation/   bancs de test LTspice, l'ADSR de 2021 et les modèles des composants
docs/img/     rendu 3D de la carte et export du schéma
```

Pour régénérer les images :
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/VCO.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/VCO.kicad_sch
```
