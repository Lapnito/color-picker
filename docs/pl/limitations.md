# Color Picker: Photo & RAL: ograniczenia

Prowadzone przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

Color Picker: Photo & RAL odczytuje kolory przez aparat telefonu, więc odczyty zależą od aparatu i światła. Ta strona wymienia, czego według źródeł aplikacja nie robi albo nie może zagwarantować.

## Jak dokładny jest odczyt z aparatu?

Odczyt z aparatu w Color Picker: Photo & RAL zależy od matrycy aparatu i warunków oświetlenia. README repozytorium mówi to wprost i zaleca dobre, neutralne oświetlenie oraz pewną rękę. Opis w sklepie przedstawia próbkowanie obszaru, kalibrację balansu bieli i wskaźnik pewności jako pomoc przy trudnym świetle. Źródła nie twierdzą, że dokładność dorównuje specjalnemu przyrządowi pomiarowemu.

## Czy dopasowanie RAL to dokładne dopasowanie farby?

Nie. Color Picker: Photo & RAL znajduje najbliższą pozycję w katalogu według Delta E (CIEDE2000). Wynik to kolor z katalogu najbliższy temu, co odczytał aparat. Źródła nie twierdzą, że dopasowana farba będzie wyglądać identycznie jak oryginalna powierzchnia.

## Jakie katalogi farb są wbudowane?

Jako wbudowany wymieniony jest tylko RAL Classic. Inne katalogi użytkownik musi zaimportować sam. Źródła nie wymieniają żadnego innego dołączonego katalogu.

## Czy symulacja daltonizmu to test wzroku?

Nie. Opis w sklepie przedstawia symulację jako podgląd palet w protanopii, deuteranopii, tritanopii i skali szarości. Nie jest opisana jako test widzenia barw u człowieka.

## Czy synchronizuje się między urządzeniami?

Jedyną opcją synchronizacji wymienioną w opisie jest opcjonalna synchronizacja z Google Drive. Kopie zapasowe są opisane jako szyfrowane i przechowywane na urządzeniu. Źródła nie opisują żadnej innej usługi w chmurze.

## Czego nie podano w opisie w sklepie?

- Minimalna wersja Androida i rozmiar: nie podano w użytych tu danych ze strony publicznej
- Rozmiaru pobierania
- Czy do synchronizacji z Google Drive potrzebne jest konto
- Liczby języków w samej aplikacji (znane są tylko języki stron w sklepach: 50 w App Store, 49 w Google Play)
- Pełnego tekstu o nowościach w wersji 2.0 (dane ze sklepu zawierają tylko jego początek)

## Kiedy lepiej wybrać inne narzędzie?

Gdy decyzja wymaga pomiaru koloru, który nie zależy od aparatu telefonu ani od światła w pomieszczeniu, aplikacja korzystająca z aparatu jest ograniczona przez oba te czynniki. Dla koloru, który już istnieje w pliku cyfrowym na komputerze, pipeta w programie graficznym na komputer odczyta wartość bezpośrednio z pliku.

Co aplikacja potrafi, zobaczysz w [funkcjach](features.md).
