# Zo gebruik je Color Picker: Photo & RAL

Onderhouden door de ontwikkelaar (lapnito.cz s.r.o.). Gecontroleerd in de stores op 2026-11-27.

## Wat heb ik nodig voordat ik begin?

Je hebt een telefoon met camera nodig en Color Picker: Photo & RAL, geïnstalleerd via de App Store of Google Play (zie [beschikbaarheid](availability.md)). Een internetverbinding is niet nodig. De vermelding beschrijft de app als volledig offline. Om kleuren met de camera of uit de galerij te halen, heeft de app toegang tot de camera en de foto's nodig.

## Hoe lees ik een kleur af met de camera?

1. Open de camera-opname in Color Picker: Photo & RAL.
2. Richt de camera op de muur, de stof of het voorwerp.
3. Bevries het beeld zodra het gebied dat je wilt in beeld is.
4. Zet de kleur vast.
5. Controleer de betrouwbaarheidsmeter. Is het licht lastig, kalibreer dan de witbalans en meet opnieuw.

De README van de repository geeft er een praktische tip bij: zorg voor goed, neutraal licht en houd de telefoon stil.

## Hoe haal ik een kleur uit een foto?

1. Kies een afbeelding.
2. Laat de app de overheersende tinten bepalen, of zet zelf meetpunten.
3. Zoom in door te knijpen als je een precieze plek nodig hebt.

## Hoe krijg ik de kleurcode?

Open de opgeslagen kleur. Color Picker: Photo & RAL toont die in HEX, RGB, HSL, CMYK, LAB en OKLCH.

## Hoe vind ik de verf die bij een kleur past?

1. Leg de kleur vast van de muur of uit een foto.
2. Vergelijk die met de ingebouwde RAL Classic-catalogus. De vergelijking gebruikt Delta E (CIEDE2000).
3. Gebruikt je verfmerk een andere catalogus, importeer die catalogus dan en vergelijk daarmee.

## Hoe controleer ik of een palet toegankelijk is?

1. Zet de kleuren in een palet en geef ze rollen.
2. Voer de contrastcontrole volgens WCAG AA/AAA uit.
3. Bekijk het palet in de simulatie van kleurenblindheid (protanopie, deuteranopie, tritanopie, grijstinten).
4. Lees het gezondheidsrapport van het palet voor dubbele kleuren, laag contrast en risico's voor het kleurenzien.

## Hoe exporteer ik kleuren naar mijn project?

Kies het palet en exporteer het in het formaat dat je programma leest: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE of ACO, Apple CLR of CSV.

## Hoe houd ik mijn bibliotheek veilig?

Maak een versleutelde back-up op het apparaat. Gebruik voor het herstellen het herstelvoorbeeld. Synchronisatie met Google Drive is optioneel.

## Hoe krijg ik een kleurcode zonder de app?

Staat de kleur al in een digitale afbeelding op een computer, dan leest de pipet in ontwerpsoftware voor de desktop de code ervan af. De README beschrijft Color Picker: Photo & RAL als hetzelfde soort hulpmiddel, maar voor oppervlakken in de echte wereld.
