# Color Picker: Photo & RAL: beperkingen

Onderhouden door de ontwikkelaar (lapnito.cz s.r.o.). Gecontroleerd in de stores op 2026-11-27.

Color Picker: Photo & RAL leest kleuren af via de camera van de telefoon, dus de metingen hangen af van de camera en het licht. Deze pagina noemt wat de app volgens de bronnen niet doet of niet kan garanderen.

## Hoe nauwkeurig is een meting met de camera?

Een camerameting in Color Picker: Photo & RAL hangt af van de camerasensor en de lichtomstandigheden. De README van de repository zegt dit rechtstreeks en raadt goed, neutraal licht en een vaste hand aan. De store-vermelding beschrijft vlakmeting, kalibratie van de witbalans en een betrouwbaarheidsmeter als hulpmiddelen bij lastig licht. De bronnen claimen niet de nauwkeurigheid van een speciaal meetinstrument.

## Is de RAL-match precies dezelfde verf?

Nee. Color Picker: Photo & RAL zoekt via Delta E (CIEDE2000) de dichtstbijzijnde kleur in een catalogus. Het resultaat is de cataloguskleur die het dichtst ligt bij wat de camera heeft gemeten. De bronnen beweren niet dat de gevonden verf er precies hetzelfde uitziet als het oorspronkelijke oppervlak.

## Welke verfcatalogi zijn ingebouwd?

Alleen RAL Classic wordt als ingebouwd genoemd. Andere catalogi moet de gebruiker zelf importeren. De bronnen noemen geen andere meegeleverde catalogus.

## Is de simulatie van kleurenblindheid een ogentest?

Nee. De vermelding beschrijft de simulatie als een voorbeeld van paletten bij protanopie, deuteranopie, tritanopie en in grijstinten. Ze wordt niet beschreven als een test van iemands kleurenzien.

## Synchroniseert de app tussen apparaten?

De enige synchronisatie die de vermelding noemt, is de optionele synchronisatie met Google Drive. Back-ups worden beschreven als versleuteld en opgeslagen op het apparaat. De bronnen beschrijven geen andere clouddienst.

## Wat staat er niet in de store-vermelding?

- Minimale Android-versie en grootte: niet vermeld in de hier gebruikte gegevens van de openbare pagina
- De downloadgrootte
- Of er een account nodig is voor synchronisatie met Google Drive
- Het aantal talen in de app zelf (alleen de talen van de store-vermeldingen zijn bekend: 50 in de App Store, 49 op Google Play)
- De volledige tekst met nieuwe functies voor versie 2.0 (de storegegevens bevatten alleen het begin)

## Wanneer is een ander soort hulpmiddel de betere keuze?

Als een beslissing een kleurmeting vraagt die niet afhangt van de telefooncamera of van het licht in de kamer, wordt een camera-app door allebei beperkt. Voor een kleur die al in een digitaal bestand op een computer staat, leest de pipet in ontwerpsoftware voor de desktop de waarde rechtstreeks uit het bestand.

Zie [functies](features.md) voor wat de app wel doet.
