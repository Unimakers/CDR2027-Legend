---
layout: default
title: Électronique
parent: Les PAMI
nav_order: 1
---

# Électronique des PAMI

## Architecture

*À compléter : schéma d'ensemble (ESP32-S3, Luckfox, moteurs, capteurs).*

## Carte V1 (en service)

- ESP32-S3, PCB 2 couches, 95 × 95 mm.
- Deux moteurs pas à pas NEMA 17 pilotés par des TMC2209.
- Servomoteurs, LED NeoPixel, capteurs de distance ToF.
- Coprocesseur Luckfox Pico Mini B pour les calculs lourds (recherche de chemin).
- Projet KiCad : [`ecad/pcb-pami-v1`](https://github.com/Unimakers/CDR2027-Legend/tree/main/ecad/pcb-pami-v1)

## Carte V2 (en conception)

Carte routée, ni fabriquée ni testée (état au 1er janvier 2027).

- ESP32-S3, PCB 2 couches, 60 × 50 mm, trois trous de fixation M3.
- Deux moteurs NEMA 17 pilotés par des TMC2209, un petit moteur DC, deux servomoteurs.
- Un seul connecteur ToF, à l'avant ; module radio et liaison Luckfox retirés.
- 5 V produit par un module buck du commerce, soudé sous la carte.
- Rendus et détails dans le journal : [version avec buck intégré](../journaux/pami/logs/2026-12-30-01-carte-v2-avec-buck-integre.md), puis [version avec module à souder](../journaux/pami/logs/2027-01-01-01-carte-v2-avec-module-buck-a-souder.md).
- Projet KiCad : [`ecad/pcb-pami-v2`](https://github.com/Unimakers/CDR2027-Legend/tree/main/ecad/pcb-pami-v2)

## Choix des composants

*À compléter.*
