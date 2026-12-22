# Jak używać Color Picker: Photo & RAL

Prowadzone przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

## Czego potrzebuję na start?

Potrzebujesz telefonu z aparatem i aplikacji Color Picker: Photo & RAL zainstalowanej z App Store lub Google Play (zobacz [dostępność](availability.md)). Połączenie z internetem nie jest potrzebne. Opis w sklepie przedstawia aplikację jako działającą w pełni offline. Do pobierania kolorów z aparatu lub galerii aplikacja potrzebuje dostępu do aparatu i zdjęć.

## Jak odczytać kolor aparatem?

1. Otwórz przechwytywanie z aparatu w Color Picker: Photo & RAL.
2. Skieruj aparat na ścianę, tkaninę lub przedmiot.
3. Zatrzymaj kadr, gdy widać wybrany fragment.
4. Zablokuj kolor.
5. Sprawdź wskaźnik pewności. Jeśli światło jest trudne, skalibruj balans bieli i odczytaj ponownie.

README repozytorium dodaje jedną praktyczną wskazówkę: używaj dobrego, neutralnego oświetlenia i trzymaj telefon nieruchomo.

## Jak pobrać kolor ze zdjęcia?

1. Wybierz obraz.
2. Pozwól aplikacji wyodrębnić dominujące odcienie albo ręcznie przypnij punkty próbek.
3. Powiększ gestem szczypania, gdy potrzebujesz dokładnego miejsca.

## Jak uzyskać kod koloru?

Otwórz zapisany kolor. Color Picker: Photo & RAL pokazuje go w HEX, RGB, HSL, CMYK, LAB i OKLCH.

## Jak dopasować kolor farby?

1. Przechwyć kolor ze ściany lub ze zdjęcia.
2. Porównaj go z wbudowanym katalogiem RAL Classic. Porównanie korzysta z Delta E (CIEDE2000).
3. Jeśli producent twojej farby używa innego katalogu, zaimportuj ten katalog i porównaj z nim.

## Jak sprawdzić dostępność palety?

1. Dodaj kolory do palety i nadaj im role.
2. Uruchom sprawdzanie kontrastu WCAG AA/AAA.
3. Obejrzyj paletę w symulacji daltonizmu (protanopia, deuteranopia, tritanopia, skala szarości).
4. Przeczytaj raport kondycji palety: duplikaty, niski kontrast i ryzyka dla widzenia barw.

## Jak wyeksportować kolory do projektu?

Wybierz paletę i wyeksportuj ją w formacie, który czyta twoje narzędzie: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE lub ACO, Apple CLR albo CSV.

## Jak zabezpieczyć bibliotekę?

Utwórz szyfrowaną kopię zapasową na urządzeniu. Przed przywróceniem skorzystaj z podglądu przywracania. Synchronizacja z Google Drive jest opcjonalna.

## Jak uzyskać kod koloru bez aplikacji?

Jeśli kolor jest już na cyfrowym obrazie w komputerze, odczyta jego kod narzędzie pipety w programie graficznym na komputer. README opisuje Color Picker: Photo & RAL jako narzędzie tego samego rodzaju dla prawdziwych powierzchni.
