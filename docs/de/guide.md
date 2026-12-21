# So nutzt du Color Picker: Photo & RAL

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

## Was brauche ich, bevor ich anfange?

Du brauchst ein Handy mit Kamera und Color Picker: Photo & RAL, installiert aus dem App Store oder von Google Play (siehe [Verfügbarkeit](availability.md)). Eine Internetverbindung ist nicht nötig. Der Store-Eintrag beschreibt die App als vollständig offline. Für die Farbauswahl per Kamera oder aus der Galerie braucht die App Zugriff auf Kamera und Fotos.

## Wie lese ich eine Farbe mit der Kamera aus?

1. Öffne in Color Picker: Photo & RAL die Kameraaufnahme.
2. Richte die Kamera auf die Wand, den Stoff oder den Gegenstand.
3. Friere das Bild ein, sobald der gewünschte Bereich zu sehen ist.
4. Fixiere die Farbe.
5. Prüfe die Zuverlässigkeitsanzeige. Bei schwierigem Licht kalibrierst du den Weißabgleich und misst noch einmal.

Die README des Repositorys gibt dazu einen praktischen Hinweis: Sorge für gutes, neutrales Licht und halte das Handy ruhig.

## Wie wähle ich eine Farbe aus einem Foto aus?

1. Wähle ein Bild aus.
2. Lass die App die dominanten Farbtöne herausziehen, oder setze Messpunkte von Hand.
3. Zoome mit zwei Fingern, wenn du eine genaue Stelle brauchst.

## Wie bekomme ich den Farbcode?

Öffne die gespeicherte Farbe. Color Picker: Photo & RAL zeigt sie in HEX, RGB, HSL, CMYK, LAB und OKLCH an.

## Wie finde ich die passende Wandfarbe?

1. Nimm die Farbe von der Wand oder aus einem Foto auf.
2. Vergleiche sie mit dem integrierten RAL-Classic-Katalog. Der Vergleich nutzt Delta E (CIEDE2000).
3. Wenn deine Farbmarke einen anderen Katalog nutzt, importiere diesen Katalog und vergleiche damit.

## Wie prüfe ich eine Palette auf Barrierefreiheit?

1. Lege die Farben in einer Palette an und gib ihnen Rollen.
2. Starte die Kontrastprüfung nach WCAG AA/AAA.
3. Sieh dir die Palette in der Farbenblindheits-Simulation an (Protanopie, Deuteranopie, Tritanopie, Graustufen).
4. Lies den Gesundheitsbericht der Palette zu Duplikaten, geringem Kontrast und Risiken für das Farbsehen.

## Wie exportiere ich Farben in mein Projekt?

Wähle die Palette und exportiere sie im Format, das dein Werkzeug liest: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE oder ACO, Apple CLR oder CSV.

## Wie sichere ich meine Bibliothek?

Erstelle ein verschlüsseltes Backup auf dem Gerät. Nutze vor dem Wiederherstellen die Vorschau. Die Synchronisierung mit Google Drive ist optional.

## Wie bekomme ich einen Farbcode ohne die App?

Wenn die Farbe schon in einem digitalen Bild auf einem Computer vorliegt, liest die Pipette in einem Desktop-Designprogramm ihren Code aus. Die README beschreibt Color Picker: Photo & RAL als dieselbe Art von Werkzeug für Oberflächen in der echten Welt.
