# **Informations Générales**

| **Réalisation**            | **Périodes** |
| :------------------------- | :----------- |
| Travail collectif sur le projet |  **lundi 12 janvier** au **jeudi 29 janvier 2026**  |
| Présentation du projet |  **vendredi 30 janvier 2026**     |

| **Chef de projet**     |
| :--------------------- |
| Konoutse Yawo          |

| **Membres du groupes** |
| :--------------------- |
| Perroud Thierry (Chef d'équipe) |
| Vuagniaux Anthony      |
| Ettouri Iman           |
| Edmonds Jason          |

---

# **Procédure:**
- Réalisation d'un **travail collectif** sur la base du CDC
- La sauvegarde et de la sécurité seront gérer **par les élèves** via github.com
- Si malheureusement une problème grave se produit, les élèves doivent prévenir le chef de projet au plus vite
- Le format du livrable sera choisi par le chef de projet

---

# **Titre**
"Autopilot RC: Détection et centrage des thermiques par IA"

---

# Matériel et logiciel à disposition
- Planeur RC (envergure ~2 m) + servos
- Capteurs : GPS, altimètre/baromètre, variomètre, éventuellement vitesse air
- Contrôleur de vol : Pixhawk ou équivalent
- Ordinateur compagnon : Raspberry Pi pour IA
- Logiciels : ArduPilot (mode Soaring), Python + IA (PyTorch/TensorFlow), Mission Planner

---

# Prérequis
- Bases en aéromodélisme (montage planeur)
- Connaissances en capteurs et électronique
- Notions de programmation (Python)
- Respect des règles de vol (120 m max, vol à vue)

---

# Descriptif du projet
## Contexte pédagogique :
Projet interdisciplinaire pour appliquer des notions en aéromodélisme, capteurs, IA, électronique embarquée.

## Objectifs :
- Détecter et exploiter les courants ascendants (thermiques) pour prolonger le vol.
- Utiliser IA pour optimiser la trajectoire.
- Le planeur doit détecter un thermique, entrer en cercle automatique pour monter, puis reprendre son vol.

## Périmètre :
- Phase 1 : Détection et centrage thermique avec autopilot + IA
- Phase 2 : Autonomie énergétique (panneaux solaires)

## Exigences :
- Détection thermique fiable
- Sécurité (retour au point de départ si problème)
- Journalisation des données (logs)

## Architecture :
Capteurs → Contrôleur de vol → IA → Commandes servos

## Contraintes :
Poids limité, autonomie batterie, respect réglementation

---

# Livrables

- Cahier des charges (ce document)
- Schéma du système
- PCB pour capteurs
- Code IA + configuration autopilot
- Rapport de tests (vols réussis, données)

---

# Points techniques évalués

1. Détection correcte des thermiques
2. Gain d’altitude en thermique
3. Stabilité du vol en mode automatique
4. Sécurité (retour automatique)
5. Qualité des données enregistrées
6. Autonomie (durée de vol)
7. Respect des règles de vol
8. Fiabilité du système (pas de crash)



