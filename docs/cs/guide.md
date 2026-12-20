# Jak používat Color Picker: Photo & RAL

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

## Co potřebuji, než začnu?

Potřebujete telefon s fotoaparátem a Color Picker: Photo & RAL nainstalovaný z App Store nebo Google Play (viz [dostupnost](availability.md)). Připojení k internetu není potřeba. Stránka v obchodě popisuje aplikaci jako plně offline. Pro snímání barev z fotoaparátu nebo z galerie potřebuje aplikace přístup k fotoaparátu a k fotkám.

## Jak zjistit barvu fotoaparátem?

1. Otevřete v Color Picker: Photo & RAL snímání fotoaparátem.
2. Namiřte fotoaparát na zeď, látku nebo předmět.
3. Zmrazte záběr, když je požadovaná oblast vidět.
4. Zamkněte barvu.
5. Zkontrolujte ukazatel spolehlivosti. Pokud je světlo problematické, zkalibrujte vyvážení bílé a změřte znovu.

README repozitáře přidává jednu praktickou radu: používejte dobré, neutrální osvětlení a držte telefon v klidu.

## Jak vybrat barvu z fotky?

1. Zvolte obrázek.
2. Nechte aplikaci vytáhnout převládající odstíny, nebo body vzorku umístěte ručně.
3. Když potřebujete přesné místo, přibližte roztažením prstů.

## Jak získat kód barvy?

Otevřete uloženou barvu. Color Picker: Photo & RAL ji ukáže v HEX, RGB, HSL, CMYK, LAB a OKLCH.

## Jak najít odpovídající barvu na zeď?

1. Sejměte barvu ze zdi nebo z fotky.
2. Porovnejte ji s vestavěným katalogem RAL Classic. Porovnání používá Delta E (CIEDE2000).
3. Pokud výrobce vaší barvy používá jiný katalog, importujte ho a porovnejte s ním.

## Jak zkontrolovat přístupnost palety?

1. Vložte barvy do palety a přiřaďte jim role.
2. Spusťte kontrolu kontrastu WCAG AA/AAA.
3. Prohlédněte si paletu v simulaci barvosleposti (protanopie, deuteranopie, tritanopie, odstíny šedi).
4. Přečtěte si zprávu o stavu palety: duplicity, nízký kontrast a rizika pro barevné vidění.

## Jak exportovat barvy do projektu?

Zvolte paletu a exportujte ji ve formátu, který váš nástroj načte: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE nebo ACO, Apple CLR nebo CSV.

## Jak ochránit svou knihovnu?

Vytvořte šifrovanou zálohu v zařízení. Před obnovením použijte náhled obnovení. Synchronizace s Google Drive je volitelná.

## Jak zjistit kód barvy bez aplikace?

Pokud je barva už v digitálním obrázku v počítači, kód přečte nástroj kapátko v grafickém programu na počítači. README popisuje Color Picker: Photo & RAL jako stejný druh nástroje pro skutečné povrchy.
