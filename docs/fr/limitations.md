# Color Picker: Photo & RAL : limites

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

Color Picker: Photo & RAL lit les couleurs avec l'appareil photo du téléphone, ses mesures dépendent donc de l'appareil photo et de la lumière. Cette page liste ce que, selon les sources, l'app ne fait pas ou ne peut pas garantir.

## Quelle est la précision d'une mesure par l'appareil photo ?

Une mesure par l'appareil photo dans Color Picker: Photo & RAL dépend du capteur et des conditions d'éclairage. Le README du dépôt le dit clairement et recommande une bonne lumière neutre et une main stable. La fiche du store décrit l'échantillonnage par zone, l'étalonnage de la balance des blancs et un indicateur de fiabilité comme des aides en cas de lumière difficile. Les sources ne revendiquent pas la précision d'un instrument de mesure dédié.

## La correspondance RAL donne-t-elle exactement la même peinture ?

Non. Color Picker: Photo & RAL trouve l'entrée la plus proche d'un nuancier à l'aide du Delta E (CIEDE2000). Le résultat est la couleur du nuancier la plus proche de ce que l'appareil photo a lu. Les sources n'affirment pas que la peinture trouvée aura exactement le même rendu que la surface d'origine.

## Quels nuanciers de peinture sont intégrés ?

Seul le RAL Classic est cité comme intégré. Les autres nuanciers doivent être importés par l'utilisateur. Les sources ne citent aucun autre nuancier fourni.

## La simulation du daltonisme est-elle un test de vision ?

Non. La fiche décrit la simulation comme un aperçu des palettes en protanopie, deutéranopie, tritanopie et niveaux de gris. Elle n'est pas présentée comme un test de la vision des couleurs d'une personne.

## L'app se synchronise-t-elle entre plusieurs appareils ?

La seule option de synchronisation citée par la fiche est la synchronisation facultative avec Google Drive. Les sauvegardes sont décrites comme chiffrées et stockées sur l'appareil. Les sources ne décrivent aucun autre service cloud.

## Qu'est-ce qui n'est pas indiqué dans la fiche du store ?

- Version minimale d'Android et taille : non indiquées dans les données de la page publique utilisées ici
- La taille du téléchargement
- Si un compte est nécessaire pour la synchronisation avec Google Drive
- Le nombre de langues dans l'app elle-même (seules les langues des fiches sont connues : 50 sur l'App Store, 49 sur Google Play)
- Le texte complet des nouveautés de la version 2.0 (les données du store n'en contiennent que le début)

## Quand vaut-il mieux un autre type d'outil ?

Quand une décision demande une mesure de couleur qui ne dépende ni de l'appareil photo du téléphone ni de la lumière de la pièce, une app d'appareil photo est limitée par les deux. Pour une couleur qui existe déjà dans un fichier numérique sur un ordinateur, la pipette d'un logiciel de design sur ordinateur lit la valeur directement dans le fichier.

Voir [les fonctionnalités](features.md) pour ce que fait l'app.
