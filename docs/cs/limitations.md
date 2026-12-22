# Color Picker: Photo & RAL: omezení

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

Color Picker: Photo & RAL čte barvy přes fotoaparát telefonu, takže výsledky závisí na fotoaparátu a světle. Tato stránka uvádí, co podle zdrojů aplikace nedělá nebo nemůže zaručit.

## Jak přesné je měření fotoaparátem?

Měření fotoaparátem v Color Picker: Photo & RAL závisí na snímači fotoaparátu a na světelných podmínkách. README repozitáře to říká přímo a doporučuje dobré, neutrální osvětlení a klidnou ruku. Stránka v obchodě popisuje měření plochy, kalibraci vyvážení bílé a ukazatel spolehlivosti jako pomůcky při obtížném světle. Zdroje netvrdí přesnost specializovaného měřicího přístroje.

## Je shoda s RAL přesná shoda barvy?

Ne. Color Picker: Photo & RAL najde nejbližší položku v katalogu podle Delta E (CIEDE2000). Výsledek je barva z katalogu nejbližší tomu, co přečetl fotoaparát. Zdroje netvrdí, že nalezená barva bude vypadat stejně jako původní povrch.

## Jaké katalogy barev jsou vestavěné?

Jako vestavěný je uveden jen RAL Classic. Jiné katalogy si musí uživatel importovat. Zdroje nejmenují žádný jiný přibalený katalog.

## Je simulace barvosleposti test zraku?

Ne. Stránka v obchodě popisuje simulaci jako náhled palet při protanopii, deuteranopii, tritanopii a v odstínech šedi. Není popsána jako test barevného vidění člověka.

## Synchronizuje se mezi zařízeními?

Jedinou možností synchronizace, kterou stránka v obchodě jmenuje, je volitelná synchronizace s Google Drive. Zálohy jsou popsány jako šifrované a uložené v zařízení. Zdroje nepopisují žádnou jinou cloudovou službu.

## Co stránka v obchodě neuvádí?

- Minimální verze Androidu a velikost: v použitých datech z veřejné stránky neuvedeny
- Velikost ke stažení
- Zda je pro synchronizaci s Google Drive potřeba účet
- Počet jazyků v samotné aplikaci (známé jsou jen jazyky stránek v obchodech: 50 v App Store, 49 na Google Play)
- Úplný text novinek k verzi 2.0 (data z obchodu obsahují jen jeho začátek)

## Kdy je lepší jiný druh nástroje?

Když rozhodnutí vyžaduje měření barvy, které nezávisí na fotoaparátu telefonu ani na světle v místnosti, je aplikace s fotoaparátem omezená obojím. U barvy, která už existuje v digitálním souboru v počítači, přečte kapátko v grafickém programu na počítači hodnotu přímo ze souboru.

Co aplikace umí, najdete ve [funkcích](features.md).
