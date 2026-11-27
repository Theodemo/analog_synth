# 🎹 Projet synthétiseur analogique – 2020/2021

*[English version](README.md)*

## 🚀 Présentation

Ce projet d'électronique consiste à concevoir et réaliser un **synthétiseur analogique** en deux temps :

* **Semestre 1 (S1) :** réalisation d'un **oscillateur commandé en tension (VCO)** qui génère un signal triangulaire dont la fréquence correspond à la note MIDI jouée.
* **Semestre 2 (S2) :** conception et intégration d'un **générateur d'enveloppe ADSR** et d'un **multiplieur (AD633)** pour mettre en forme l'amplitude du signal, afin que le son se rapproche d'un véritable instrument.

---

## 🎯 Objectifs pédagogiques

* Mettre en pratique les connaissances d'électronique de l'année.
* Dimensionner et concevoir un système complet répondant à un cahier des charges.
* Étudier et caractériser expérimentalement les sous-systèmes.
* Câbler et tester les circuits sur plaque d'essai.
* Dépanner et valider les blocs fonctionnels au fur et à mesure.
* Apprendre à lire et exploiter la documentation technique (MIDI, MCV4, AOP, AD633, circuits logiques, etc.).
* Travailler en équipe avec des outils de gestion de projet (Agile/Kanban).
* Rédiger un **rapport technique** présentant les résultats et la méthode.

---

## ⚙️ Cahier des charges

### Semestre 1 – VCO

* **Signal de sortie :**

  * Triangulaire, symétrique, de valeur moyenne nulle.
  * **Amplitude de 10 V crête à crête.**
  * Fréquence correspondant à la note jouée (sortie CV du MCV4).

* **Contraintes :**

  * Condensateur **C = 15 nF**.
  * Résistance **R3 = 82 kΩ**.
  * **AOP TL081**, alimentation ±13 V.
  * Autres résistances à calculer pour respecter le cahier des charges.

---

### Semestre 2 – ADSR et mise en forme du signal

* **Entrées venant du MCV4 :**

  * **Sortie CV1 :** tension proportionnelle à la fréquence (mode Hz/V).
  * **Sortie GATE :** signal logique (0–12 V) qui indique la durée d'appui sur la touche.

* **Blocs fonctionnels :**

  * **VCO intégré** : module fourni qui génère un signal triangulaire à la fréquence de la note.
  * **Générateur d'enveloppe (ADSR) :**

    * Temps d'attaque (AT) : 100 ms (vs = 3 V à AT/2, vs = 4,2 V à AT).
    * Temps de déclin (DT) : 100 ms (vs descend à 3 V).
    * Niveau de maintien (SL) : 2 V.
    * Temps de relâchement (RT) : réglable entre 250 et 400 ms.
  * **Multiplieur (AD633) :** combine le signal triangulaire du VCO avec l'enveloppe ADSR.
  * **Étage de sortie :** amplification réglable, compatible casque et haut-parleur.

* **Contraintes :**

  * Alimentations : ±15 V pour l'analogique, +5 V régulé pour la logique (famille HCT).
  * Condensateur de sortie Cout = 0,47 µF, non polarisé.
  * Niveaux du signal GATE entre 9 et 12 V.
  * La remise à zéro de l'enveloppe doit être gérée.
  * Les monostables doivent être redéclenchables (compensation par diode nécessaire).
  * ADSR réalisée avec des interrupteurs (HEF4066), un décodeur (74HCT138) et des tensions de commande.

---

## 🧰 Matériel et ressources

* **Clavier MIDI** (alimenté en 12 V).
* **Convertisseur MIDI-CV MCV4** (alimenté en 12 V, mode Hz/V).
* Plaque d'essai et composants du labo (résistances, condensateurs, interrupteurs, régulateurs).
* **Module VCO intégré** (fourni, à base de TL082).
* **Multiplieur AD633**.
* Oscilloscope (Tektronix, procédure d'acquisition fournie).
* Alimentations : ±15 V et +5 V.

---

## 📅 Déroulement

* **Semestre 1 (S1) :** conception et réalisation du VCO → génération de la fréquence.
* **Semestre 2 (S2) :**

  1. Conception du générateur d'enveloppe ADSR (composants logiques et analogiques).
  2. Intégration ADSR + VCO + multiplieur AD633.
  3. Test et validation du synthétiseur complet.
  4. Documentation des simulations et des mesures réelles (LTspice + oscilloscope).

---

## 📑 Livrables

* Synthétiseur entièrement câblé sur la plaque d'essai du labo.
* Fichiers de simulation LTspice (VCO + ADSR + système complet).
* Tableur de recalcul rapide des valeurs des composants (d'après le cahier des charges).
* Rapport technique de groupe (8 pages maximum) comprenant :

  * Le contexte et l'analyse fonctionnelle.
  * La caractérisation détaillée et la preuve du respect du cahier des charges.
  * La méthode de travail en équipe et les compétences acquises.

---

## 📊 Résultats

**Logique de commande de l'ADSR** : deux signaux de commande (Va, Vb), issus du signal GATE, pilotent un décodeur 74HCT138. Via des inverseurs 74HCT04, le décodeur ferme l'un des quatre interrupteurs analogiques HEF4066 (Ctrl0 à Ctrl3), ce qui choisit comment le condensateur de sortie se charge ou se décharge pendant chaque phase de l'enveloppe.

![Câblage de la logique ADSR](assets/img/main.png)

**Simulations LTspice** des phases de l'enveloppe :

| Attaque (AT = 100 ms) | Déclin vers le maintien | Relâchement | Remise à zéro |
|---|---|---|---|
| ![Attaque](assets/img/simu_AT.png) | ![Déclin](assets/img/simu_sc_st.png) | ![Relâchement](assets/img/simu_RT.png) | ![Remise à zéro](assets/img/simu_reset.png) |

---

## 📁 Contenu du dépôt

| Chemin | Contenu |
|---|---|
| `Rapport_VCO.pdf`, `Rapport_ADSR.pdf` | Rapports techniques du semestre 1 (VCO) et du semestre 2 (ADSR) |
| `Tableur_VCO.ods`, `Tableur_ADSR.ods` | Tableurs qui recalculent les valeurs des composants à partir du cahier des charges |
| `dossier_simulation_VCO/`, `dossier_simulation_ADSR/` | Schémas et modèles LTspice |
| `library/` | Bibliothèques de composants LTspice |
| `documentations/` | Fiches techniques et sujet du projet |
| `assets/img/` | Figures |

---

## ✍️ Auteurs

Projet d'équipe réalisé dans le cadre du cours d'**électronique de 1re année (2020/2021)** à l'ENIB.

## 🌟 Licence

Projet pédagogique.
