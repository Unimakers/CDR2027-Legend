# Carte PAMI V2

Carte électronique des PAMI (petits robots autonomes) pour la Coupe de France de Robotique 2027.

**État au 2027-01-01 : routée, ni fabriquée ni testée.** Le 5 V vient d'un module buck du commerce, soudé sous la carte. L'ancienne carte, celle des PAMI actuels, est dans [`../pcb-pami-v1`](../pcb-pami-v1/).

| Version | Date | Commit | 5 V |
|:--|:--|:--|:--|
| Buck intégré | 2026-12-30 | `3713f43` | AP63300 et 7 composants à souder |
| **Module buck (actuelle)** | 2027-01-01 | `1f87e82` | un module à souder sous la carte |

Rendus et explications : [journal des PAMI](../../docs/journaux/pami/logs/), logs du 2026-12-30 et du 2027-01-01.

## Fonctions

Carte autour d'un ESP32-S3-WROOM-1U (antenne externe, modèle **sans PSRAM octale**) :

- 2 NEMA 17 avec 2 drivers TMC2209 SilentStepStick (U8 : moteur B, U9 : moteur A), enfichés sur barrettes femelles
- 1 moteur DC N20 avec un driver RZ7899 (U1), un seul sens de rotation
- 2 servomoteurs 5 V, 1 capteur ToF VL53L0X, 1 MPU, 1 écran TFT
- LED NeoPixel embarquée (D6) et sortie pour une guirlande
- Arrêt d'urgence de puissance par P-MOS, bouton d'équipe, tirette de lancement
- Mesure de la tension batterie (R14 270 k / R15 33 k, IO6)
- USB-C pour la programmation

Retiré par rapport à la V1 : MCP23008, LTC4412, 2e driver DC, 3 des 4 ToF, AS5600, radio, LiDAR, liaison Luckfox.

## Connecteurs

| Repère | Fonction | Broches, dans l'ordre (1 = pad carré) |
|:--|:--|:--|
| J1 | USB-C | |
| J6 | Batterie, XT30U-M | GND, 12 V |
| J9 (`ES`) | Arrêt d'urgence | BAU+, GND |
| J22 / J14 | Moteur A / moteur B (NEMA 17) | 4 fils de phase |
| J12 | Moteur DC, sous le driver U9 | M1+, M1- |
| J23 / J26 | Servo 0 (IO18) / servo 1 (IO8) | GND, 5 V, signal |
| J8 | Guirlande NeoPixel | 5 V, signal, GND |
| J2 | Capteur ToF, femelle | 5 V, GND, SCL1, SDA1, GPIOX, XSHUT0 |
| MPU1 | MPU, femelle | SDA2, SCL2, GND, 5 V |
| J3 | Écran, femelle | GND, 3V3, SCLK, MOSI, RST, DC, CS, 3V3 |
| J5 / J7 | Bouton d'équipe / tirette | signal, GND |

## Mécanique

- Contour **60 × 50 mm**, 2 couches, 1,6 mm, angles arrondis R3,5.
- 3 trous **M3** symétriques. Depuis le coin haut gauche, carte vue de dessus : H1 (30 ; 14,5), H3 (3,85 ; 40,85), H4 (56,15 ; 40,85) mm.
- Le module buck dépasse d'environ **4,3 mm sous la carte**, en haut à gauche (centre à 9,75 ; 21,55 mm).

## Alimentation

- Batterie sur J6, puis coupure par le P-MOS AO4407A4 commandé par l'arrêt d'urgence (J9). Batterie pas encore choisie.
- Module buck U2 : 5 à 30 V en entrée, 5 V en sortie. Polarité et dimensions vérifiées sur un module réel. C'est un abaisseur : il lui faut plus de 5 V en entrée pour tenir ses 5 V. Compter environ 7 V, ordre de grandeur **à mesurer en charge**.
- Deux diodes SS34 relient le 5 V du buck (D3) et celui de l'USB-C (D2). D3 sera peut-être remplacée par un fusible CMS de 3 A.
- Si D3 devient un fusible, l'USB seul peut renvoyer du 5 V dans le module et le 12 V : essai à faire, moteurs et batterie débranchés.
- 3,3 V par un AMS1117-3.3 (U4).

## Montage

1. Souder le module buck sous la carte, avec un isolant (Kapton) entre les deux. Respecter IN+, IN-, OUT+ et OUT-.
2. Souder C11 surélevé de 3,5 mm : il passe au-dessus de D3 et d'un pad du module.
3. Poser la vis de H3, à tête basse, **avant** C6.
4. Souder C4 et C6 couchés vers la gauche, en respectant les repères + et -.
5. Enficher les drivers en dernier.

Premier allumage : alimentation limitée en courant, sans les drivers, puis contrôle du 5 V et du 3,3 V.

## Travailler sur la carte

- Ouvrir `pcb-pami.kicad_pro` avec **KiCad 10**. Les empreintes et modèles 3D propres au projet sont dans `Modules.pretty` et `Modules.3dshapes`, en chemins relatifs : les versionner avec la carte.
- Avant un push : enregistrer et fermer la carte, relancer le DRC, mettre à jour ce fichier et le skill `electronique-pami`, puis suivre les règles de commit de [`CLAUDE.md`](../../CLAUDE.md).
- DRC au 2027-01-01 : 0 liaison manquante, 0 défaut d'isolation. Erreurs connues : 5 chevauchements d'encombrement et 9 pads GND avec peu de branches thermiques.

## Reste à faire

- Mettre à jour la BOM (dossier `bom/`, non versionné) : module buck, XT30U-M, barrettes femelles, fusible éventuel.
- Reporter les trous de vis et l'épaisseur du module dans la CAO du châssis.
- Vérifier la LED D1 (valeur vide dans le schéma).
- Fabriquer, tester, puis adapter le firmware (`fw/fw-pami-carte-v2`).
