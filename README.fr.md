# Synthétiseur analogique – VCO, ADSR et VCA

*[English version](README.md)*

Une voix de synthétiseur analogique : un **oscillateur commandé en tension** (signal triangulaire), un **générateur d'enveloppe ADSR** et un **multiplieur AD633** utilisé comme VCA. Le projet s'est fait en deux temps :
- **2020–2021, ENIB, sur plaques d'essai.** C'était un projet d'équipe d'électronique de 1re année. Le VCO est venu au semestre 1, l'ADSR et le VCA au semestre 2. On jouait la voix avec un clavier MIDI, à travers un convertisseur MIDI-CV MCV4. Les circuits ont été dimensionnés avec des tableurs et LTspice, puis montés et mesurés sur plaques d'essai.
- **2026, KiCad, sur PCB.** Les mêmes circuits sont regroupés dans un seul schéma et routés sur une carte double face avec des composants CMS. La révision B corrige les erreurs de la première reprise et met la conception aux bonnes pratiques.

![Vue 3D de la carte](docs/img/pcb_3d.png)

## Circuit (carte révision B)

![Schéma](docs/img/schematic.png)

**VCO** (entrée `J2`, CV). Un étage TL074 (U4A) transmet la tension de commande avec un gain de +1 ou −1, choisi par un MOSFET **2N7002**. Il attaque un intégrateur (U4B, 15 nF C0G), dont la sortie monte ou descend en rampe. Un trigger de Schmitt inverseur (U4C) surveille la rampe et commute le MOSFET à chaque seuil, ce qui inverse la rampe. La sortie est un triangle dont la fréquence est proportionnelle à la tension de commande : f ≈ Vc / (4 · R14 · C6 · Vseuil), avec Vseuil = ±Vsat · R16/(R15+R16).

**ADSR** (entrée `J3`, GATE). Le gate passe par un pont R1/R2 (÷3) écrêté entre 0 et 5 V par une BAT54S. Son front montant, transmis par C1, déclenche un monostable **74HCT123** (t ≈ 0,45 · R4 · C2 ≈ 100 ms, la durée d'attaque). Un décodeur **74HCT238** (A0 = gate, A1 = monostable) transforme la phase en cours en une seule ligne active, et quatre interrupteurs analogiques **HEF4066** relient la résistance correspondante au condensateur d'enveloppe C3 (470 nF, C0G ou film) :

| Sortie du décodeur | État | Résistance | Phase |
|---|---|---|---|
| Y3 | gate + monostable | R10 vers VDD | attaque |
| Y1 | gate seul | R9 vers le niveau de maintien | déclin puis maintien |
| Y2 | monostable seul | R6 vers GND | relâchement rapide (gate plus court que l'attaque) |
| Y0 | repos | R5 vers GND | relâchement |

Le niveau de maintien (R7/R8, ≈ 1,9 V) est tamponné par U5B. L'enveloppe est tamponnée par U4D, à entrée JFET, si bien que le courant de polarisation de l'AD633 ne décharge pas C3. Le pont est dimensionné pour des gates de 6 V ou plus (le MCV4 fournit 9 à 12 V) ; pour des gates de 5 V, il faut augmenter R2.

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

La révision A, reprise directe du montage sur plaque d'essai, contenait des erreurs qui auraient empêché la carte de fonctionner :
- symbole AD633 au mauvais brochage ;
- broches de commande et de signal du HEF4066 inversées ;
- résistances d'attaque et de temporisation du monostable non reliées à VDD ;
- entrées du trigger de Schmitt inversées ;
- entrées CMOS en l'air ;
- pas de connecteur de sortie, pas de découplage.

La révision B les corrige et passe aussi à des amplis TL074H/TL072H, un décodeur 74HCT238 (à la place du 74HCT138 et du 74HCT04), un régulateur L78L05, des résistances en série E96 et des condensateurs de temporisation C0G ou film.

## Version 2020–2021 sur plaque d'essai

Points principaux du cahier des charges :
- **VCO (semestre 1) :** triangle symétrique de valeur moyenne nulle, 10 V crête à crête, à la fréquence de la note jouée (sortie CV du MCV4, mode Hz/V). Composants imposés : C = 15 nF, R = 82 kΩ, AOP TL081 sous ±13 V.
- **ADSR (semestre 2) :**
  - attaque de 100 ms, puis déclin de 100 ms jusqu'à un maintien de 2 V ;
  - relâchement réglable de 250 à 400 ms ;
  - gate de 9 à 12 V venant du MCV4 ;
  - ±15 V pour l'analogique, 5 V régulé pour la logique HCT ;
  - enveloppe réalisée avec un décodeur 74HCT138, des interrupteurs HEF4066 et des tensions de commande.

**Logique de commande de l'ADSR.** Deux signaux de commande, issus du gate, pilotent le décodeur 74HCT138. Via des inverseurs 74HCT04, le décodeur ferme l'un des quatre interrupteurs HEF4066 (Ctrl0 à Ctrl3), ce qui choisit comment le condensateur d'enveloppe se charge ou se décharge pendant chaque phase.

![Câblage de la logique ADSR](docs/img/2021_adsr_logic.png)

**Simulations LTspice** des phases de l'enveloppe :

| Attaque (AT = 100 ms) | Déclin vers le maintien | Relâchement | Remise à zéro |
|---|---|---|---|
| ![Attaque](docs/img/2021_sim_attack.png) | ![Déclin](docs/img/2021_sim_decay_sustain.png) | ![Relâchement](docs/img/2021_sim_release.png) | ![Remise à zéro](docs/img/2021_sim_reset.png) |

Les rapports techniques (`docs/2021/Rapport_VCO.pdf`, `Rapport_ADSR.pdf`) détaillent le dimensionnement et les mesures. Les tableurs (`Tableur_VCO.ods`, `Tableur_ADSR.ods`) recalculent les valeurs des composants à partir du cahier des charges.

## Simulations

`simulation/` contient les fichiers LTspice :
- `circuits/Ensemble_VCO.asc` : le VCO complet de 2020 ;
- `circuits/ADSR_S2P_2021_Final.asc` : l'ADSR complet de 2021 ;
- `tests/` : bancs de test de l'adaptation de l'entrée gate (`Adaptation 1`, `Adaptation 2`), de la charge du condensateur d'enveloppe dans chaque phase (`Ctrl0` à `Ctrl3`) et du multiplieur AD633 (`multiplieur_02`) ;
- `models/` : modèles du TL081, du TL074, de l'AD633, du CD4066, de la logique 74HCT et du régulateur.

Les résultats `.raw` et `.log` ne sont pas versionnés : lancer une simulation les régénère. Le schéma KiCad affecte certaines broches autrement que ces simulations (entrées du décodeur, unités des amplis, entrées de l'AD633) pour raccourcir le routage ; la fonction est la même.

## État

Le synthétiseur de 2021 fonctionnait sur plaques d'essai. La carte révision B passe l'ERC et le DRC mais n'a pas encore été fabriquée ni testée. Avant de la commander, il vaut mieux resimuler le VCO avec les modèles TL07xH : les seuils du trigger de Schmitt dépendent de l'excursion de sortie des amplis, donc l'échelle en Hz/V peut légèrement bouger.

## Organisation du dépôt

```
kicad/            projet KiCad 10 (révision B) : analog_synth.kicad_sch, .kicad_pcb, .kicad_sym (symbole AD633)
simulation/       LTspice : circuits/, tests/, models/
docs/img/         rendu de la carte, schéma, figures de 2021
docs/2021/        rapports de 2021, tableurs de dimensionnement, sujet et cahier des charges
docs/datasheets/  fiches techniques des composants et du matériel (AOP, logique, AD633, MCV4, clavier)
```

Pour régénérer les images (`pdftoppm` est fourni avec Poppler) :
```bash
kicad-cli pcb render -o docs/img/pcb_3d.png --side top --quality high kicad/analog_synth.kicad_pcb
kicad-cli sch export pdf -o schematic.pdf kicad/analog_synth.kicad_sch
pdftoppm -png -r 145 -singlefile schematic.pdf docs/img/schematic
```

## Auteurs

2020–2021 : projet d'équipe du cours d'électronique de 1re année à l'ENIB. 2026 : reprise sous KiCad. Projet pédagogique.
