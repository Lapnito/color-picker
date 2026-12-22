# Come usare Color Picker: Photo & RAL

Curato dallo sviluppatore (lapnito.cz s.r.o.). Verificato sugli store il 2026-11-27.

## Cosa mi serve prima di iniziare?

Ti servono uno smartphone con fotocamera e Color Picker: Photo & RAL installata dall'App Store o da Google Play (vedi [disponibilità](availability.md)). Non serve una connessione a internet. La scheda descrive l'app come completamente offline. Per prelevare colori dalla fotocamera o dalla galleria, l'app ha bisogno dell'accesso alla fotocamera e alle foto.

## Come rilevo un colore con la fotocamera?

1. Apri la cattura con fotocamera in Color Picker: Photo & RAL.
2. Punta la fotocamera sulla parete, sul tessuto o sull'oggetto.
3. Blocca l'inquadratura quando la zona che ti interessa è visibile.
4. Blocca il colore.
5. Controlla l'indicatore di affidabilità. Se la luce è difficile, calibra il bilanciamento del bianco e ripeti la lettura.

Il README del repository aggiunge un consiglio pratico: usa una luce buona e neutra e tieni il telefono fermo.

## Come prendo un colore da una foto?

1. Scegli un'immagine.
2. Lascia che l'app estragga le tonalità dominanti, oppure fissa a mano i punti di campionamento.
3. Zooma con due dita quando ti serve un punto preciso.

## Come ottengo il codice del colore?

Apri il colore salvato. Color Picker: Photo & RAL lo mostra in HEX, RGB, HSL, CMYK, LAB e OKLCH.

## Come trovo la vernice di un colore?

1. Cattura il colore dalla parete o da una foto.
2. Confrontalo con il catalogo RAL Classic integrato. Il confronto usa Delta E (CIEDE2000).
3. Se la tua marca di vernici usa un altro catalogo, importalo e fai il confronto con quello.

## Come controllo se una palette è accessibile?

1. Inserisci i colori in una palette e assegna loro dei ruoli.
2. Avvia il controllo del contrasto WCAG AA/AAA.
3. Guarda la palette nella simulazione del daltonismo (protanopia, deuteranopia, tritanopia, scala di grigi).
4. Leggi il report sullo stato della palette per duplicati, contrasto basso e rischi per la visione dei colori.

## Come esporto i colori nel mio progetto?

Scegli la palette ed esportala nel formato che legge il tuo strumento: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE o ACO, Apple CLR o CSV.

## Come tengo al sicuro la mia libreria?

Crea un backup cifrato sul dispositivo. Prima di ripristinare, usa l'anteprima del ripristino. La sincronizzazione con Google Drive è facoltativa.

## Come ottengo il codice di un colore senza l'app?

Se il colore è già in un'immagine digitale su un computer, lo strumento contagocce di un programma di grafica per desktop ne legge il codice. Il README descrive Color Picker: Photo & RAL come lo stesso tipo di strumento, ma per le superfici del mondo reale.
