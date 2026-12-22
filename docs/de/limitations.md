# Color Picker: Photo & RAL: Grenzen

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

Color Picker: Photo & RAL liest Farben über die Handykamera aus, deshalb hängen die Messwerte von Kamera und Licht ab. Diese Seite listet auf, was die App laut den Quellen nicht kann oder nicht garantieren kann.

## Wie genau ist eine Messung mit der Kamera?

Eine Kameramessung in Color Picker: Photo & RAL hängt vom Kamerasensor und von den Lichtverhältnissen ab. Die README des Repositorys sagt das direkt und empfiehlt gutes, neutrales Licht und eine ruhige Hand. Der Store-Eintrag beschreibt Flächenmessung, Weißabgleich und eine Zuverlässigkeitsanzeige als Hilfen bei schwierigem Licht. Die Quellen behaupten nicht, dass die App so genau ist wie ein eigenes Messgerät.

## Ist der RAL-Treffer genau dieselbe Farbe?

Nein. Color Picker: Photo & RAL sucht per Delta E (CIEDE2000) den nächstliegenden Eintrag in einem Katalog. Das Ergebnis ist die Katalogfarbe, die dem Kamerawert am nächsten kommt. Die Quellen behaupten nicht, dass die gefundene Farbe genauso aussieht wie die ursprüngliche Oberfläche.

## Welche Farbkataloge sind eingebaut?

Nur RAL Classic wird als eingebaut genannt. Andere Kataloge muss der Nutzer selbst importieren. Die Quellen nennen keinen weiteren mitgelieferten Katalog.

## Ist die Farbenblindheits-Simulation ein Sehtest?

Nein. Der Store-Eintrag beschreibt die Simulation als Vorschau von Paletten bei Protanopie, Deuteranopie, Tritanopie und in Graustufen. Sie wird nicht als Test des Farbsehens einer Person beschrieben.

## Synchronisiert die App zwischen Geräten?

Die einzige Synchronisierung, die der Store-Eintrag nennt, ist die optionale Synchronisierung mit Google Drive. Backups werden als verschlüsselt und auf dem Gerät gespeichert beschrieben. Die Quellen beschreiben keinen anderen Cloud-Dienst.

## Was steht nicht im Store-Eintrag?

- Android-Mindestversion und Größe: in den hier genutzten Daten der öffentlichen Seite nicht angegeben
- Die Downloadgröße
- Ob für die Synchronisierung mit Google Drive ein Konto nötig ist
- Die Zahl der Sprachen in der App selbst (bekannt sind nur die Sprachen der Store-Einträge: 50 im App Store, 49 bei Google Play)
- Der vollständige Text zu den Neuerungen in Version 2.0 (die Store-Daten enthalten nur den Anfang)

## Wann ist ein anderes Werkzeug die bessere Wahl?

Wenn eine Entscheidung eine Farbmessung braucht, die weder von der Handykamera noch vom Raumlicht abhängt, ist eine Kamera-App durch beides begrenzt. Für eine Farbe, die schon in einer digitalen Datei auf einem Computer vorliegt, liest die Pipette in einem Desktop-Designprogramm den Wert direkt aus der Datei.

Was die App kann, steht unter [Funktionen](features.md).
