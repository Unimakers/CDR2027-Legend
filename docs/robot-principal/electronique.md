---
layout: default
title: Électronique
parent: Le robot principal
nav_order: 1
---

# Électronique du robot principal

## Architecture

La carte électronique du robot principal centralise la logique, les moteurs, les capteurs et une partie des actionneurs.

- **ESP32-S3-WROOM-1** : contrôleur principal. Il pilote les drivers de moteurs, les codeurs, l’IHM, l’écran, les composants I2C, le lidar LD06 et les actionneurs Dynamixel.
- **Luckfox Pico Mini B** : coprocesseur de calcul, relié à l’ESP32 par l’UART3. Il peut également recevoir directement les données d’un lidar LD06.
- **Quatre drivers de moteurs** : TMC2209 en 24 V, avec une empreinte EZ2209 disponible en alternative.
- **Deux buses I2C** : un bus pour l’IHM et un bus pour les cartes d’actionneurs.
- **Capteurs** : deux codeurs AMT102-V et un ou deux lidars LD06 selon la répartition retenue.
- **Actionneurs** : deux PCA9685, des servomoteurs, des pompes, des électrovannes, des moteurs pas à pas et des Dynamixel.
- **Interface utilisateur** : boutons, tirette, écran LCD et LED WS2812B.

![Architecture de la carte principale](medias/architecture-carte-principale.jpg)

## La carte

La carte custom mesure **100 × 174 mm** et comporte **4 couches**. Elle possède un trou central destiné au passage des câbles. Le premier routage est terminé : la vérification KiCad ne reporte plus aucune piste non connectée ni court-circuit.

Le routage est organisé en plusieurs zones :

- actionneurs en haut de la carte ;
- modules moteurs de chaque côté du trou central ;
- logique autour de l’ESP32 et du port USB-C ;
- entrée batterie, arrêt d’urgence et régulateurs en bas à droite.

![Carte routée du robot principal](medias/pcb-routage-v1.jpg)

## Navigateur interactif KiCad

Le schéma et le routage sont directement navigables ci-dessous. Utilisez les panneaux du lecteur pour changer de feuille, afficher les informations des composants ou inspecter le PCB.

{% include kicad.html src="assets/kicad/head_v1" %}

Le schéma est découpé en huit feuilles : principale, puissance, drivers, actionneurs, IHM, capteurs, Luckfox et USB.

## Alimentation

La batterie est reliée à la carte par un connecteur XT60 et protégée par un fusible de 15 A. Un relais **G2RL-1-E**, piloté par le connecteur « BAU », coupe le rail 24 V alimentant les moteurs et les actionneurs en cas d’arrêt d’urgence.

Les rails d’alimentation sont :

- **3,3 V** : logique de la carte, via un TSR1-2433E ;
- **5 V** : logique via un TSR2-2450 ;
- **12 V** : rails 12V1 et 12V2 pour les actionneurs ;
- **5 V puissance** : rails 5VP1 pour les servomoteurs et 5VP2 pour les électrovannes ;
- **24 V** : moteurs pas à pas et puissance des actionneurs.

Quatre convertisseurs 24 V / 5 A alimentent les rails 12 V et 5 V de puissance. Une alimentation TEN 50-2411 est prévue en face arrière comme renfort possible pour les servomoteurs si le convertisseur 5 A n’est pas suffisant.

![Alimentation de la carte](medias/alimentation-carte.jpg)

## Microcontrôleurs et communication

### ESP32-S3-WROOM-1

L’ESP32-S3 est le contrôleur principal. Il contrôle notamment :

- les quatre moteurs pas à pas à travers les signaux STEP, DIR et EN ;
- les codeurs AMT102-V ;
- l’IHM avec le bus I2C 1 ;
- les PCA9685 avec le bus I2C 2 ;
- l’écran LCD en SPI ;
- les LED NeoPixel ;
- le lidar LD06 sur son entrée dédiée ;
- les Dynamixel par UART0 avec un circuit de direction.

### Luckfox Pico Mini B

Le Luckfox apporte une puissance de calcul supplémentaire. Il communique avec l’ESP32 via l’UART3 et peut recevoir directement les données d’un LD06. Un connecteur de debug donne accès aux broches IO_B2 et IO_B3.

### Bus de communication

- **I2C 1** : MCP23008 de l’IHM ;
- **I2C 2** : deux PCA9685 des actionneurs ;
- **UART3** : liaison ESP32–Luckfox ;
- **UART0** : bus un fil des Dynamixel ;
- **SPI** : écran LCD ;
- **USB-C** : programmation et débogage de l’ESP32.

## Moteurs pas à pas

La carte embarque quatre modules moteurs TMC2209 SilentStepStick en 24 V. Une empreinte EZ2209 est câblée en parallèle sur chaque emplacement afin de permettre son utilisation comme alternative.

Les quatre moteurs sont répartis autour du trou central. Deux signaux d’activation sont disponibles : EN1 pour les moteurs 1 et 2, EN2 pour les moteurs 3 et 4.

![Feuille des drivers](medias/drivers-carte.jpg)

![Modules moteurs routés autour du trou central](medias/drivers-routage-v1.jpg)

## Actionneurs

Deux PCA9685 pilotent les actionneurs sur le bus I2C 2 :

- PCA9685 0x41 : jusqu’à 16 servomoteurs sur quatre connecteurs de quatre sorties ;
- PCA9685 0x40 : jusqu’à huit pompes RZ7889 et huit électrovannes commandées par des MOSFET AO3400A.

Une broche OE commune permet de couper toutes les sorties des deux cartes. Des résistances de 220 Ω sont en série sur les signaux servo.

Les Dynamixel sont branchés sur le bus UART0 à travers un SN74LVC2G241, qui convertit l’UART en liaison série un fil avec une commande de direction. Ils sont alimentés en 12 V.

![Feuille actionneurs](medias/actionneurs-carte.jpg)

## Capteurs

### Codeurs

Deux codeurs **AMT102-V** mesurent la position des modules de roue codeuse. Leurs signaux 5 V passent par des convertisseurs de niveau BOB-12009 avant d’être lus par l’ESP32 en 3,3 V.

### Lidar

Deux connecteurs LD06 sont présents :

- un pour l’alimentation et les données reçues par le Luckfox ;
- un pour les données reçues directement par l’ESP32.

![Feuille des capteurs](medias/capteurs-carte.jpg)

### Luckfox Pico Mini B

Le coprocesseur apporte une puissance de calcul supplémentaire et peut lire directement un LD06. Sa liaison UART3 avec l’ESP32 utilise des résistances de 1 kΩ, avec une diode Schottky protégeant son alimentation 5 V.

![Feuille Luckfox](medias/luckfox-carte.jpg)

## IHM

L’interface utilise un MCP23008 sur le bus I2C 1. Il lit les boutons team, init, lds, bt1 et bt2, ainsi que la tirette. Il contrôle aussi le reset de l’écran et la sortie OE des actionneurs.

La carte reçoit un écran LCD en SPI et gère trois LED WS2812B chaînées pour les informations lumineuses.

![Feuille IHM](medias/ihm-carte.jpg)

## USB et programmation

Le port USB-C sert à programmer et déboguer l’ESP32. Les lignes D+ et D− sont protégées par un USBLC6-2SC6. Le bus VBUS est protégé par une diode Schottky, avec des résistances CC de 5,1 kΩ.

La logique 3,3 V étant alimentée par le régulateur placé après l’entrée 24 V, la programmation doit être effectuée avec la batterie branchée : l’alimentation USB seule ne fournit pas nécessairement le 3,3 V.

![Feuille USB](medias/usb-carte.jpg)

![Zone logique et puissance routée](medias/logique-puissance-routage-v1.jpg)

## État actuel

- Schéma découpé en huit feuilles.
- Premier routage terminé sur une carte 4 couches de 100 × 174 mm.
- DRC sans piste non connectée ni court-circuit.
- Zones actionneurs, drivers, logique et puissance placées.
- Sérigraphie et documentation directement imprimée sur la carte à terminer.
- Vérifications électriques à poursuivre avant fabrication.

## Points ouverts

- Vérifier le niveau 3,3 V des WS2812B, normalement alimentées en 5 V.
- Ajouter les tirages internes ou externes des boutons reliés au MCP23008.
- Finaliser le câblage des micro-pas des EZ2209 et du PDN_UART des TMC2209.
- Vérifier les brochages UART du Luckfox, les connecteurs AMT102-V et les signaux Dynamixel.
- Valider les tensions et les références des condensateurs proches des rails 24 V et 5 V.
- Finaliser la sérigraphie, notamment pour identifier les connecteurs et les rails.

## Fichiers

- Projet KiCad : [`ecad/robot principal/head V1`](https://github.com/Unimakers/CDR2027-Legend/tree/main/ecad/robot%20principal/head%20V1)
- Journaux associés : [lancement de la carte](../journaux/robot-principal/logs/2026-11-07-01-lancement-de-la-carte-electronique.md), [schéma complet](../journaux/robot-principal/logs/2026-11-12-01-schema-puissance-actionneurs-ihm.md) et [fin du premier routage](../journaux/robot-principal/logs/2026-11-22-01-fin-du-premier-routage.md).
