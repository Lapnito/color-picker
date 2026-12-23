# Color Picker: Photo & RAL: limiti

Curato dallo sviluppatore (lapnito.cz s.r.o.). Verificato sugli store il 2026-11-27.

Color Picker: Photo & RAL legge i colori con la fotocamera del telefono, quindi le sue letture dipendono dalla fotocamera e dalla luce. Questa pagina elenca ciò che, secondo le fonti, l'app non fa o non può garantire.

## Quanto è precisa una lettura con la fotocamera?

Una lettura con la fotocamera in Color Picker: Photo & RAL dipende dal sensore della fotocamera e dalle condizioni di luce. Il README del repository lo dice chiaramente e consiglia una luce buona e neutra e una mano ferma. La scheda dello store descrive il campionamento per area, la calibrazione del bilanciamento del bianco e un indicatore di affidabilità come aiuti quando la luce è difficile. Le fonti non dichiarano la precisione di uno strumento di misura dedicato.

## L'abbinamento RAL corrisponde esattamente alla vernice?

No. Color Picker: Photo & RAL trova la voce più vicina in un catalogo tramite Delta E (CIEDE2000). Il risultato è il colore del catalogo più vicino a quello letto dalla fotocamera. Le fonti non affermano che la vernice trovata apparirà identica alla superficie originale.

## Quali cataloghi di vernici sono integrati?

Solo RAL Classic è indicato come integrato. Gli altri cataloghi devono essere importati dall'utente. Le fonti non citano nessun altro catalogo incluso.

## La simulazione del daltonismo è un test della vista?

No. La scheda descrive la simulazione come un'anteprima delle palette in protanopia, deuteranopia, tritanopia e scala di grigi. Non è descritta come un test della visione dei colori di una persona.

## Si sincronizza tra dispositivi?

L'unica opzione di sincronizzazione citata nella scheda è la sincronizzazione facoltativa con Google Drive. I backup sono descritti come cifrati e salvati sul dispositivo. Le fonti non descrivono nessun altro servizio cloud.

## Cosa non indica la scheda dello store?

- Versione minima di Android e dimensione: non indicate nei dati della pagina pubblica usati qui
- La dimensione del download
- Se serve un account per la sincronizzazione con Google Drive
- Il numero di lingue dentro l'app (si conoscono solo le lingue delle schede: 50 sull'App Store, 49 su Google Play)
- Il testo completo delle novità della versione 2.0 (i dati dello store ne contengono solo l'inizio)

## Quando è meglio un altro tipo di strumento?

Quando una decisione richiede una misura del colore che non dipenda dalla fotocamera del telefono né dalla luce della stanza, un'app basata sulla fotocamera è limitata da entrambe. Per un colore che esiste già in un file digitale su un computer, il contagocce di un programma di grafica per desktop legge il valore direttamente dal file.

Vedi [funzioni](features.md) per sapere cosa fa l'app.
