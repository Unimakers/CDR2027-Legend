---
title: "Carte PAMI V2 : module buck externe à souder sous la carte"
date: 2027-01-01
sujet: Électronique
description: "Le buck intégré est remplacé par un module 5 V tout fait, soudé sous la carte. Placement et routage repris, trous de vis symétriques, modèles 3D complets."
vignette: 2027-01-01-carte-034be2f5c8bb.png
sources: ["20fd3e24f856", "4efc77e815ee", "2834e0c015b1", "034be2f5c8bb", "d27a4e3ddc11", "79598f14ac3e", "ff8947f966a7"]
---
**Avant** : la [version avec buck intégré]({{ '/journaux/pami/logs/2026-12-30-01-carte-v2-avec-buck-integre.html' | relative_url }}) demandait d'acheter et de souder un par un les composants du convertisseur 5 V.

**Décision** : les remplacer par un module buck du commerce, soudé en une seule pièce. La carte garde ses dimensions de 60x50 mm, ses 2 couches et ses fonctions.

{% include media.html fichier="2027-01-01-carte-034be2f5c8bb.png" legende="Vue 3D de la version avec module buck : les drivers TMC2209 sont enfichés sur leurs barrettes femelles" %}

## Le module buck

Le module accepte 5 à 30 V en entrée et sort 5 V. Il mesure environ 17,5 x 12 mm pour 4,3 mm d'épaisseur et se raccorde par quatre points : IN+, IN-, OUT+ et OUT-.

{% include media.html fichier="2027-01-01-carte-d27a4e3ddc11.png" legende="Dessous de la carte : le module buck et ses quatre points de soudure, repérés sur la sérigraphie" %}

- **Sous la carte** : le module est trop grand pour tenir sur le dessus avec le reste.
- **Pads traversants** : quatre trous de 1,5 mm permettent de le souder depuis l'une ou l'autre face. L'empreinte mesure 18,5 mm de long, pour laisser de la place à la soudure.
- **À l'horizontale** : une première disposition verticale ne laissait que 0,2 mm avec le connecteur du moteur A. Il reste maintenant 2 mm de ce côté et 3,1 mm du côté de l'USB-C.

**Résultat** : la polarité et les dimensions ont été vérifiées sur un module réel, elles correspondent à l'empreinte.

**Conséquence** : les huit composants du buck intégré disparaissent et un seul module les remplace. Il dépasse d'environ 4,3 mm sous la carte. Le châssis doit laisser cette place.

## Ce qui change

| | Buck intégré | Module à souder |
|:--|:--|:--|
| Convertisseur 5 V | AP63300 et 7 composants autour | 1 module |
| Emplacement | Face avant, à gauche | Sous la carte, à gauche |
| Pistes | 557 | 538 |
| Vias | 278 | 209 |
| Plus petit trou | 0,2 mm | 0,3 mm |
| Connecteurs ToF et MPU | Barrettes mâles | Barrettes femelles |
| Condensateurs des drivers | Debout, sur les trous de vis | Couchés sous les drivers |

<div class="log-galerie">
{% include media.html fichier="2027-01-01-carte-4efc77e815ee.png" legende="Vue de dessus avec les drivers en place" %}
{% include media.html fichier="2027-01-01-carte-2834e0c015b1.png" legende="Sans les drivers : condensateurs couchés et trous de vis dégagés" %}
</div>

## Trous de vis et condensateurs

**Problème** : sur la version précédente, les condensateurs des drivers recouvraient en partie les deux trous de vis du bas.

**Décision** : garder trois trous M3, symétriques par rapport à l'axe de la carte. Les deux trous du bas sont écartés à 52,3 mm l'un de l'autre, et les condensateurs C4 et C6 sont couchés vers la gauche sous les drivers. Une disposition à quatre trous a été essayée puis écartée : elle n'était pas symétrique et serrait trop le bouton BOOT.

**À retenir** : la vis du bas à gauche (H3) doit avoir une tête basse et se poser avant de souder C6. Le condensateur du 5 V (C11) reste debout, surélevé de 3,5 mm sur ses pattes pour passer au-dessus de la diode D3 et d'un pad du module.

## Routage

Le placement autour du module a été repris, puis la carte routée en respectant les largeurs prévues par type de signal : 1,8 mm pour le 12 V, 1,1 mm pour le 5 V, 0,75 mm pour les NEMA 17 et 0,7 mm pour le moteur DC.

- Une large liaison 12 V sur la face arrière alimente le driver de droite, car le passage du dessus est trop étroit entre les connecteurs des servos.
- Les vias GND ont été régénérés et les îlots de cuivre isolés supprimés.
- Les vias du moteur DC passent à 1 mm. Ce moteur sera un N20, qui consomme peu.

<div class="log-galerie">
{% include media.html fichier="2027-01-01-carte-79598f14ac3e.png" legende="Cuivre de la face avant" %}
{% include media.html fichier="2027-01-01-carte-ff8947f966a7.png" legende="Cuivre de la face arrière, vu par transparence depuis le dessus : la liaison 12 V est la large bande du bas" %}
</div>

**Résultat** : la vérification KiCad (DRC) ne relève ni liaison manquante, ni court-circuit, ni défaut d'isolation. Les trous trop petits et les vias trop proches de H3 sont corrigés. Il reste cinq chevauchements d'encombrement entre composants et neuf pads GND reliés au plan de masse par peu de branches.

## Modèles 3D

**Nouveauté** : les pièces qui manquaient sur les vues 3D ont été modélisées : le module buck, l'ESP32-S3-WROOM-1U, les drivers, le connecteur XT30 et les condensateurs. Les empreintes et les modèles sont rangés dans le projet KiCad : la carte s'affiche en entier après un simple téléchargement du dépôt.

## À prévoir

- Mettre à jour la liste des composants (BOM).
- Reporter la nouvelle position des trous de vis et l'épaisseur du module dans la CAO du châssis.
- Décider du remplacement de la diode D3 par un fusible CMS de 3 A. La diode D2 de l'USB-C reste en place.
- Fabriquer la carte, puis mesurer la tension d'entrée minimale à laquelle le module tient encore ses 5 V en charge. Rien n'est testé pour l'instant.
