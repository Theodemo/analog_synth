# Voix de synthétiseur analogique – schéma et PCB KiCad

*[English version](README.md)*

Une voix de synthétiseur analogique complète sur une seule carte : un **oscillateur commandé en tension** (signal triangulaire), un **générateur d'enveloppe ADSR** et un **multiplieur AD633** utilisé comme VCA, avec un régulateur 5 V pour la logique. C'est la reprise sous KiCad du synthétiseur analogique monté sur plaques d'essai à l'ENIB en 2020–2021 ([clavier_midi](https://github.com/Theodemo/clavier_midi)) : les mêmes circuits, regroupés dans un seul schéma et routés sur une carte double face avec des composants CMS. Commencé en novembre 2026 ; révision B en décembre 2026.

![Vue 3D de la carte](docs/img/pcb_3d.png)

## Circuit

![Schéma](docs/img/schematic.png)

**VCO** (entrée `J2`, CV). Un étage TL074 (U4A) transmet la tension de commande avec un gain de +1 ou −1, choisi par un MOSFET **2N7002**. Il attaque un intégrateur (U4B, 15 nF C0G), dont la sortie monte ou descend en rampe. Un trigger de Schmitt inverseur (U4C) surveille la rampe et commute le MOSFET à chaque seuil, ce qui inverse la rampe. La sortie est un triangle dont la fréquence est proportionnelle à la tension de commande : f ≈ Vc / (4 · R14 · C6 · Vseuil), avec Vseuil = ±Vsat · R16/(R15+R16).

**ADSR** (entrée `J3`, GATE). Le gate passe par un pont R1/R2 (÷3) écrêté entre 0 et 5 V par une BAT54S. Son front montant, transmis par C1, déclenche un monostable **74HCT123** (t ≈ 0,45 · R4 · C2 ≈ 100 ms, la durée d'attaque). Un décodeur **74HCT238** (A0 = gate, A1 = monostable) transforme la phase en cours en une seule ligne active, et quatre interrupteurs analogiques **HEF4066** relient la résistance correspondante au condensateur d'enveloppe C3 (470 nF, C0G ou film) :

| Sortie du décodeur | État | Résistance | Phase |
|---|---|---|---|
| Y3 | gate + monostable | R10 vers VDD | attaque |
| Y1 | gate seul | R9 vers le niveau de maintien | déclin puis maintien |
| Y2 | monostable seul | R6 vers GND | relâchement rapide (gate plus court que l'attaque) |
| Y0 | repos | R5 vers GND | relâchement |

Le niveau de maintien (R7/R8, ≈ 1,9 V) est tamponné par U5B. L'enveloppe est tamponnée par U4D, à entrée JFET, si bien que le courant de polarisation de l'AD633 ne décharge plus C3. Le pont est dimensionné pour des gates de 6 V ou plus (12 V nominal) ; pour des gates de 5 V, il faut augmenter R2.

**VCA.** L'**AD633** calcule W = X1 · Y1 / 10 V (enveloppe × triangle ; X2, Y2 et Z à la masse). U5A tamponne la sortie, qui sort par R17 (1 kΩ) vers `J4`.

**Alimentation.** `J1` (JST-XH détrompé) amène VCC, GND et VSS (±12 à ±15 V). Chaque rail passe par une diode Schottky SS14 qui bloque une alimentation inversée, avec 10 µF de réservoir. Un **L78L05** (SOT-89) fournit le 5 V de la logique (VDD). Chaque broche d'alimentation a son propre condensateur de 100 nF.

## PCB

90 × 60 mm, deux couches, quatre trous de fixation M3.
- Entrées sur le bord gauche (CV, GATE), sortie sur le bord droit (OUT), alimentation sur le bord haut.
- Partie analogique en haut (VCO, VCA, tampons) ; logique en bas (monostable, décodeur).
- Les signaux sont routés sur la face avant. La face arrière est un plan de masse, avec seulement quelques courts sauts, et une coulée de masse sur la face avant y est reliée par des vias de couture.
- Pistes d'alimentation de 0,4 mm (classe de nets `Power`), pistes de signal de 0,25 mm.
- Points de test : TRI, ENV, GATE, VCC, VDD, VSS, GND.

L'ERC et le DRC sont propres (0 erreur, 0 avertissement), sans écart entre le schéma et la carte.

## Révision B

La révision A, reprise directe du montage de 2021, contenait plusieurs erreurs qui auraient empêché la carte de fonctionner :
- symbole AD633 au mauvais brochage, Z en l'air et X2 relié à la masse par 25,5 MΩ ;
- broches de commande (E) et de signal (Y) du HEF4066 inversées ;
- résistance d'attaque reliée à GND au lieu de VDD ;
- résistance de temporisation du monostable reliée à rien ;
- entrées du trigger de Schmitt inversées, si bien que le VCO ne pouvait pas osciller ;
- entrées CMOS en l'air (dont la remise à zéro du monostable) ;
- pas de connecteur de sortie, pas de découplage ;
- carte incomplètement routée, avec deux pistes en court-circuit.

La révision B corrige ces erreurs et apporte aussi :
- des changements de composants : TL081 ×5 → TL074H + TL072H, 74HCT138 + 74HCT04 → 74HCT238, LM7805 TO-220 → L78L05 SOT-89 ;
- des résistances en série E96 ;
- des condensateurs C0G ou film pour l'intégrateur et l'enveloppe ;
- un nouveau placement et un nouveau routage.

## Simulations

`simulation/` contient les fichiers LTspice qui ont servi au dimensionnement :
- `circuits/ADSR_S2P_2021_Final.asc` : l'ADSR complet du projet de 2021 ;
- `Shéma Test/` : bancs de test de l'adaptation de l'entrée gate (`Adaptation 1`, `Adaptation 2`), de la charge du condensateur d'enveloppe dans chaque phase (`Ctrl0` à `Ctrl3`) et du multiplieur AD633 (`multiplieur_02`) ;
- `models/` : modèles du TL081, du TL074, de l'AD633, du CD4066, de la logique 74HCT et du régulateur.

Le schéma KiCad affecte certaines broches autrement que les simulations de 2021 (entrées du décodeur, unités des amplis) pour raccourcir le routage ; la fonction est la même.

## État

La révision B passe l'ERC et le DRC mais n'a pas encore été fabriquée ni testée. Avant de la commander, il vaut mieux resimuler le VCO avec les modèles TL07xH : les seuils du trigger de Schmitt dépendent de l'excursion de sortie des amplis, donc l'échelle en Hz/V peut légèrement bouger.

## Organisation du dépôt

```
kicad/        projet KiCad 10 : VCO.kicad_sch, VCO.kicad_pcb, VCO.kicad_sym (symbole AD633)
simulation/   bancs de test LTspice, l'ADSR de 2021 et les modèles des composants
docs/img/     rendu 3D de la carte et export du schéma
```

Pour régénérer les images (`pdftoppm` est fourni avec Poppler) :
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/VCO.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/VCO.kicad_sch
pdftoppm -png -r 145 -singlefile schematic.pdf docs/img/schematic
```
