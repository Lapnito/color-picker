# Comment utiliser Color Picker: Photo & RAL

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

## De quoi ai-je besoin pour commencer ?

Il vous faut un smartphone avec appareil photo et Color Picker: Photo & RAL installé depuis l'App Store ou Google Play (voir [disponibilité](availability.md)). Aucune connexion internet n'est nécessaire. La fiche décrit l'app comme entièrement hors ligne. Pour relever des couleurs avec l'appareil photo ou dans la galerie, l'app a besoin d'accéder à l'appareil photo et aux photos.

## Comment relever une couleur avec l'appareil photo ?

1. Ouvrez la capture par appareil photo dans Color Picker: Photo & RAL.
2. Pointez l'appareil photo vers le mur, le tissu ou l'objet.
3. Figez l'image quand la zone voulue est dans le cadre.
4. Verrouillez la couleur.
5. Vérifiez l'indicateur de fiabilité. Si la lumière est difficile, étalonnez la balance des blancs et mesurez à nouveau.

Le README du dépôt ajoute un conseil pratique : utilisez une bonne lumière neutre et tenez le téléphone immobile.

## Comment prendre une couleur sur une photo ?

1. Choisissez une image.
2. Laissez l'app extraire les teintes dominantes, ou placez des points d'échantillonnage à la main.
3. Zoomez en pinçant l'écran quand vous avez besoin d'un point précis.

## Comment obtenir le code d'une couleur ?

Ouvrez la couleur enregistrée. Color Picker: Photo & RAL l'affiche en HEX, RGB, HSL, CMYK, LAB et OKLCH.

## Comment trouver la peinture qui correspond à une couleur ?

1. Capturez la couleur sur le mur ou sur une photo.
2. Comparez-la au nuancier RAL Classic intégré. La comparaison utilise le Delta E (CIEDE2000).
3. Si votre marque de peinture utilise un autre nuancier, importez-le et comparez avec lui.

## Comment vérifier l'accessibilité d'une palette ?

1. Mettez les couleurs dans une palette et attribuez-leur des rôles.
2. Lancez la vérification du contraste WCAG AA/AAA.
3. Prévisualisez la palette dans la simulation du daltonisme (protanopie, deutéranopie, tritanopie, niveaux de gris).
4. Lisez le bilan de santé de la palette pour repérer les doublons, les contrastes faibles et les risques pour la vision des couleurs.

## Comment exporter les couleurs vers mon projet ?

Choisissez la palette et exportez-la dans le format que lit votre outil : CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE ou ACO, Apple CLR ou CSV.

## Comment protéger ma bibliothèque ?

Créez une sauvegarde chiffrée sur l'appareil. Avant de restaurer, utilisez l'aperçu de restauration. La synchronisation avec Google Drive est facultative.

## Comment obtenir le code d'une couleur sans l'app ?

Si la couleur se trouve déjà dans une image numérique sur un ordinateur, l'outil pipette d'un logiciel de design sur ordinateur lit son code. Le README décrit Color Picker: Photo & RAL comme le même type d'outil, mais pour les surfaces du monde réel.
