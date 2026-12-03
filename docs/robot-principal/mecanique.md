---
layout: default
title: Mécanique
parent: Le robot principal
nav_order: 2
---

# Mécanique du robot principal

La CAO est sur [Onshape](https://cad.onshape.com/documents/a1dd7e986cf35e5710cc0af1/v/c28c25944dc0cfd69f9db5c7/e/192be7f926e66b5b2fba6ecb).

## Base roulante

### Châssis

Le châssis du robot principal est une version améliorée de celui utilisé l’année précédente. Son architecture a été conservée, avec une optimisation de l’encombrement vertical permettant d’ajouter un étage électronique dédié aux composants et aux cartes du robot.

Cette organisation sur plusieurs niveaux libère de l’espace dans le châssis, facilite l’intégration de l'électroniques et améliore l’accès aux différents éléments. La structure sur l’image 2 représente l’ancien modèle, dont la hauteur a été optimisée pour obtenir la nouvelle version.

#### Ancien châssis

![Ancien châssis](medias/ancien-chassis.png)

#### Nouveau châssis

![Nouveau châssis](medias/nouveau-chassis.png)

### Mobilité

Concervation du principe de roues moulé, supprésion du roulement pour laissé la place au modules d'asservissement, les moteurs sont fixés par le bas.

![Roues et moteurs](medias/roues-moteurs.png)

### Asservissement

L’asservissement en position du robot principal repose sur des modules encodeurs indépendants. Chaque module utilise un encodeur **AMT102-V** relié à une roue codeuse par un axe. Un joint torique assure l’adhérence de la roue au sol. Les rails IGUS permettent au module de coulisser verticalement et de maintenir le contact permanent avec le sol.

La première version assemblait la roue entre deux pièces de support intégrant des roulements. Elle comportait toutefois plusieurs défauts : rail trop permissif, tolérances créant des frottements, axe fragile, ressorts mal placés et roulement difficile à extraire.

Une seconde version a été développée pour corriger ces points avec un rail prismatique, des tolérances réduites pour la roue, un axe plus grand et le ressort déplacé près de l’encodeur.

#### Module encodeur, première version

![Première version du module encodeur](medias/module-encodeur-v1.jpg)

#### Test de la première version

![Module encodeur après les tests](medias/module-encodeur-test-v1.jpg)

#### Module encodeur, seconde version

![Seconde version du module encodeur](medias/module-encodeur-v2.jpg)

Voir les journaux du [21 octobre 2026](../journaux/robot-principal/logs/2026-10-21-01-developpement-du-module-encodeur.md) et du [22 octobre 2026](../journaux/robot-principal/logs/2026-10-22-01-test-du-module-encodeur-et-v2.md).

### Détection

### IHM 

## Actionneurs

###

- Servo FS5115M et réducteur qui entraînent une crémaillère.
- Coulisse sur un rail igus fixé à un MakerBeam.
- Rotation des murs par un servo SG90 ; aspiration et rotation à concevoir.
- Fichiers STL : [`mcad/robot-principal/actionneur`](https://github.com/Unimakers/CDR2027-Legend/tree/main/mcad/robot-principal/actionneur)
