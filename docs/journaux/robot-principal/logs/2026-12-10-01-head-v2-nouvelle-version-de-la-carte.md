---
title: "Head V2 : nouvelle version de la carte du robot principal"
date: 2026-12-10
sujet: Électronique
description: "La carte passe en V2 : drivers TMC2209 seuls, nouveau contour de 100 × 190 mm adapté au châssis, placement repris et début du routage."
vignette: 2026-12-10-electronique-5d3976fd8983.jpg
sources: ["ce8eab370963", "5d3976fd8983", "e375db34fb29", "6e6f98b4ad33"]
---
## Pourquoi une V2

**Constat** : le routage de la V1 était trop dense, en particulier autour des drivers, qui portaient chacun deux empreintes (TMC2209 et EZ2209). Le connecteur de debug du Luckfox (J6) gênait aussi son port USB, et la forme de la carte ne correspondait plus au châssis.

**Décision** : créer une carte head V2, copie indépendante de la V1, commencée le 2026-12-08. La V1 reste dans le dépôt telle quelle mais ne sera pas fabriquée : la V2 la remplace. La V2 a ses propres tables de librairies, en chemins relatifs, et s'ouvre sur n'importe quel PC.

## Schéma

- Les empreintes EZ2209 sont retirées : la V2 n'accepte plus que les TMC2209, ce qui libère de la place autour des drivers.
- Les composants ont été renumérotés après ce retrait.
- Les condensateurs d'alimentation des moteurs (VM) des TMC2209 passent à 220 µF 35 V, en boîtier de 8 mm de diamètre : un 220 µF 35 V ne tient pas en 6,3 mm.

## Nouveau contour et placement

**Nouveauté** : la carte mesure 100 × 190 mm et n'a plus de trou central. Une encoche de 16 mm de chaque côté réduit la largeur à 68 mm sur la partie haute, où se trouvent les actionneurs et les moteurs, pour suivre la forme du châssis.

- Actionneurs : zone reprise de la V1.
- Moteurs : chaque TMC2209 est placé contre son connecteur moteur, au bord de la carte. Les Dynamixel sont au centre.
- En bas : l'ESP32 au centre avec le port USB-C au bord de la carte, le Luckfox à gauche avec son USB vers le bord et J6 à l'autre bout, l'entrée d'alimentation (XT60, fusible, relais d'arrêt d'urgence) à droite, les boutons au bord bas.

{% include media.html fichier="2026-12-10-electronique-5d3976fd8983.jpg" legende="Vue d'ensemble de la carte V2 : encoches de chaque côté sur la partie haute, actionneurs en haut, moteurs au milieu, logique et alimentation en bas" %}

{% include media.html fichier="2026-12-10-electronique-6e6f98b4ad33.jpg" legende="Zone du bas : Luckfox à gauche, ESP32 et USB-C au centre, entrée batterie, fusible et relais d'arrêt d'urgence à droite" %}

**Décision** : les TMC2209 sont montés sur barrettes femelles, donc surélevés. Leurs deux condensateurs de 100 nF et leurs deux cavaliers de micro-pas sont placés sous le module, entre les rangées de broches. Le condensateur de 220 µF et le connecteur moteur restent à côté.

{% include media.html fichier="2026-12-10-electronique-e375db34fb29.jpg" legende="Les quatre TMC2209 avec leurs 100 nF sous le module, leur 220 µF et leur connecteur moteur au bord ; les Dynamixel et les codeurs au centre" %}

## Début du routage

**Résultat** : le 2026-12-10, le contour de la carte est fermé et le routage a commencé par les sorties du PCA9685 des pompes et électrovannes (U10). Des vias font passer ces pistes sur une autre couche pour laisser la face avant libre vers les résistances des servomoteurs.

**À prévoir** : finir le routage, puis travailler la sérigraphie et la documentation imprimée sur la carte.
