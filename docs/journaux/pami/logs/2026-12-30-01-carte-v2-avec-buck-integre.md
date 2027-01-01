---
title: "Carte PAMI V2 : version finale avec buck intégré"
date: 2026-12-30
sujet: Électronique
description: "La carte V2 de 60x50 mm est entièrement routée avec son convertisseur 12 V vers 5 V intégré (AP63300). Composants du buck, rendus et points à corriger."
vignette: 2026-12-30-carte-ab1ad3562b08.png
sources: ["ea431ffaa281", "91b9ed942f4d", "a09dbe1f0e45", "ab1ad3562b08", "0b7d07cf78b4", "4920da96ee2c", "85b4a1173e64"]
---
**Résultat** : la carte PAMI V2 est entièrement routée, dans sa version finale avec buck intégré. Elle n'est ni fabriquée ni testée.

{% include media.html fichier="2026-12-30-carte-ab1ad3562b08.png" legende="Vue 3D de la version avec buck intégré" %}

Cette vue 3D est incomplète : l'ESP32-S3, les deux drivers TMC2209 et le connecteur XT30 n'avaient pas encore de modèle 3D. Seuls leurs pads ou leurs trous sont visibles.

## La carte

La carte mesure 60x50 mm, en 2 couches, et porte 557 pistes et 278 vias.

- **En haut** : LED témoin 3,3 V, boutons RST et BOOT, connecteurs du capteur ToF et du MPU.
- **À gauche** : port USB-C, puis le buck dans son cadre en pointillés.
- **À droite** : ESP32-S3-WROOM-1U (antenne externe, modèle sans PSRAM) et connecteur de l'écran.
- **Au centre** : LED NeoPixel et connecteur XT30 de la batterie.
- **En bas** : les deux drivers TMC2209 des NEMA 17, le driver RZ7899 du moteur DC sous celui de gauche, la sortie NeoPixel et les deux servos.

<div class="log-galerie">
{% include media.html fichier="2026-12-30-carte-91b9ed942f4d.png" legende="Vue de dessus : le buck est dans le cadre en pointillés, sous le port USB-C" %}
{% include media.html fichier="2026-12-30-carte-a09dbe1f0e45.png" legende="Vue de dessous : résistances et condensateurs CMS" %}
</div>

## Le buck intégré

**Objectif** : produire le 5 V de la carte à partir de la batterie, sans module externe. Le convertisseur est réalisé directement sur le PCB autour d'un AP63300, un régulateur à découpage synchrone donné pour 3,8 à 32 V en entrée et 3 A en sortie, avec un découpage à 500 kHz.

{% include media.html fichier="2026-12-30-carte-0b7d07cf78b4.png" legende="Le buck intégré : condensateurs de sortie en haut, inductance, puis l'AP63300 entre C21 et le condensateur d'entrée, et le pont de résistances en bas" %}

| Repère | Valeur | Rôle |
|:--|:--|:--|
| U11 | AP63300WU | Convertisseur 12 V vers 5 V |
| L1 | 6,8 µH | Inductance de sortie |
| C22 | 10 µF 50 V | Condensateur d'entrée, collé à la broche VIN |
| C21 | 100 nF | Condensateur de bootstrap |
| C23, C24 | 22 µF | Condensateurs de sortie |
| R16, R17 | 27 kΩ et 5,1 kΩ | Pont de résistances qui règle la tension de sortie |

**Tension de sortie** : le régulateur compare le pont à sa référence de 0,8 V, soit 0,8 × (1 + 27 / 5,1) = 5,04 V.

**Placement** : le condensateur d'entrée est au plus près du régulateur, la liaison vers l'inductance est courte et large, et le pont de résistances est à côté de la broche de mesure. Ces trois points limitent les parasites créés par le découpage.

**Alimentation de la carte** : le 12 V de la batterie passe par le transistor de l'arrêt d'urgence avant d'atteindre le buck et les drivers. Le 5 V du buck et celui de l'USB-C se rejoignent ensuite par deux diodes SS34 (D3 et D2). Un AMS1117 produit le 3,3 V.

## Routage

<div class="log-galerie">
{% include media.html fichier="2026-12-30-carte-4920da96ee2c.png" legende="Cuivre de la face avant" %}
{% include media.html fichier="2026-12-30-carte-85b4a1173e64.png" legende="Cuivre de la face arrière, vu par transparence depuis le dessus" %}
</div>

## Vérification

**Résultat** : la vérification KiCad (DRC) ne relève aucune liaison manquante.

**Problème** : il reste des points à corriger avant une fabrication.

- 18 trous sont plus petits que le minimum de 0,3 mm fixé dans le projet, dont ceux de 0,2 mm sous l'ESP32.
- Des vias GND sont trop proches du trou de vis H3 : 0,19 mm au lieu de 0,25 mm.
- Les condensateurs C4 et C6 recouvrent en partie les trous de vis H3 et H4, et débordent du bord de la carte.

**Constat** : cette version demande d'acheter et de souder un par un tous les composants du buck.

**À prévoir** : une version de la carte qui reçoit un module buck tout fait, à souder en une seule pièce.
