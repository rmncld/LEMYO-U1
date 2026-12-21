# LEMYO U1

Une édition Windows indépendante de Snapmaker Orca 2.4.2, avec une vue U1 intégrée et le suivi des courbes en Z (ZAA).

[English](README.md) · [Captures](docs/SCREENSHOTS.md) · [ZAA : fonctionnement et vérifications](docs/ZAA.md)

**Bêta communautaire pour Windows 64 bits.** [Télécharger l’installateur et les sources complètes](https://github.com/rmncld/LEMYO-U1/releases/tag/v2.4.2-lemyo-beta.1-r8).

Ce dépôt regroupe la présentation, les captures et les vérifications. Les sources correspondantes de l’application sont jointes à la release. L’archive inchangée des dépendances est liée dans ses notes.

![Vue LEMYO U1](docs/images/u1-dashboard.png)

## Révision 8 — 2.4.2.8

Le Color Mixing permet de modifier les pourcentages de deux ou trois filaments et propose davantage de mélanges compatibles. L’aperçu Filament affiche leur teinte estimée ; la vue Outil conserve les couleurs réelles des composants.

Le G-code exporté a été contrôlé : les filaments virtuels sont remplacés par les vrais changements d’outil aux hauteurs prévues. Sur quelques couches seulement, les proportions sont arrondies : quatre couches ne peuvent pas représenter exactement 20/60/20. [Contrôles, capture et séquences exportées](docs/COLOR-MIXING.md).

Les onglets Calibration et Gestionnaire de filaments, l’inventaire RFID conservé et les estimations de consommation de la révision 7 restent inclus.

## Les ajouts

- Une vue U1 regroupant les têtes actives ou parquées, les buses remontées par la machine, les températures, les bobines, les détails des filaments et les compteurs de prises de tête.
- Le suivi des courbes en Z (ZAA), repris d'OrcaSlicer et intégré dans Qualité et dans le tranchage U1.
- Les commandes, informations d'impression, fichiers et préférences accessibles dans cette vue, en réutilisant la connexion de l'imprimante.
- La sélection de plusieurs filaments pour envoyer les demandes natives de chargement ou déchargement à la suite, avec le suivi des états reçus.
- Un choix expérimental des filaments à décharger après leur dernière utilisation, tenant compte de leur affectation réelle aux têtes.
- Un installateur personnalisé avec raccourcis et désinstallation. Les préférences sont conservées lors des mises à jour et de la désinstallation.

L'import 3MF, le multicolore, les profils et les connexions LAN/Cloud existent déjà dans Snapmaker Orca. Notre apport est leur intégration ou leur extension dans LEMYO, pas leur invention. Le firmware n'est pas modifié.

## Le ZAA, avec des trajectoires vérifiées

![Réglages ZAA dans Qualité](docs/images/zaa-quality-settings.png)

Le ZAA fait varier la hauteur le long des trajectoires compatibles pour mieux suivre la surface. Il ne supprime pas toutes les démarcations sur tous les modèles.

Le travail d'origine vient d'[OrcaSlicer, PR 12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736), par adob / Matthias Nott et les contributeurs. Nous l'avons intégré et adapté à la U1, notamment pour la segmentation des couleurs, les couches de l'aperçu et le nouveau tranchage après modification des réglages. Les crédits et la licence AGPL sont conservés.

Sur le bloc ondulé de TeachingTech, à réglages PLA identiques : **aucun mouvement extrudé avec variation Z sans l'option, contre 8 672 avec le ZAA**. Temps estimés : 37 min 04 s et 37 min 30 s. La qualité d'impression physique reste à comparer avec la même bobine.

![Trajectoire réelle et référence plane](docs/images/zaa-toolpath-comparison.png)

Cette figure compare une trajectoire réelle avec sa référence plane nominale ; ce n'est pas une photo de deux impressions. [Détails et résultats](docs/ZAA.md).

## Mise à jour de la bêta actuelle

L’installateur de la bêta 1 contient la révision Windows **2.4.2.8**. Les lanceurs LEMYO 2.4.2.6 et suivants détectent cette mise à jour ; les versions plus anciennes nécessitent une première installation manuelle. Les préférences, l’inventaire et les estimations sont conservés. La réparation des raccourcis est incluse. Aucune bêta 2 n’a été créée. [Instructions de mise à jour](docs/UPDATES.md).

## Installation et limites

Windows 10/11 64 bits. Installateur : `LEMYO-U1-2.4.2-beta1-r8-Windows-x64-Setup.exe`. Les composants officiels manquants sont récupérés automatiquement ; une connexion Internet peut être nécessaire au premier démarrage. Aucun dossier TEST ni Orca déjà installé n'est requis. L'exécutable n'est pas signé.

Les préférences sont conservées dans `%LOCALAPPDATA%/LEMYO-U1/Data`. La connexion utilise le service officiel et les identifiants de chaque utilisateur.

Les compteurs de prises de tête sont ceux de la machine depuis sa mise en service. Les informations de filament dépendent des données remontées ou déclarées sur la U1. Choisir une marque dans Préparer ne réécrit pas le RFID et ne change pas automatiquement le nom sur l'écran de l'imprimante. Les profils ne dispensent pas d'une calibration adaptée.

Le déchargement après dernière utilisation reste expérimental, volontaire et à tester sous surveillance. Les animations locales de l'écran tactile ne sont pas déclenchées à distance.

Projet communautaire indépendant. [Licence](LICENSE.txt) et [présentation amont](docs/UPSTREAM-README.md) conservées ; il ne s'agit pas d'une version officielle Snapmaker.
