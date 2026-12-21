# Nastavení

Všechna desetinná pole přijímají desetinnou čárku i tečku. Hodnota se použije po opuštění pole nebo stisknutí Enteru. Tlačítka `−` a `+` napravo od každého číselného pole ji mění krokem odpovídajícím dané veličině a nepřekročí povolený rozsah. Velikost okna lze měnit tažením za okraj nebo maximalizací; pole šířky a výšky pracovní plochy mají prostor pro ruční zadání hodnoty i tlačítka. Hodnoty níže jsou výchozí profil aplikace, nikoli univerzální hodnoty pro každý stroj a materiál.

## Obecná nastavení

| Pole | Význam | Výchozí hodnota |
| --- | --- | --- |
| Jazyk | Jazyk celého rozhraní | Čeština |
| Předvolby pracovní plochy | Pojmenované rozměry X × Y pro jednotlivé stroje | 200 × 130 mm |
| Mezera mezi deskami | Volný prostor mezi automaticky rozmístěnými deskami | 3 mm |
| Bezpečný okraj | Odstup panelizace od okraje pracovní plochy | 5 mm |
| Automatická rotace | Dovolí otočení desky o 90° při panelizaci | Zapnuto |
| Zrcadlení Bottom | Off, Mirror X nebo Mirror Y kolem středu desky | Off |

Aktivní předvolba pracovní plochy se používá shodně pro náhled, panelizaci, tisk a všechny exporty. Bezpečný okraj nenahrazuje kontrolu skutečných upínek a pojezdu.

## Profil Wegstr

| Pole | Význam | Výchozí hodnota |
| --- | --- | --- |
| Bezpečné Z | Výška rychloposuvu nad pracovním počátkem | 2 mm |
| Tloušťka materiálu | Informace o deskovém materiálu | 1,5 mm |
| Hloubka izolace | Záporná hloubka izolačního frézování | -0,08 mm |
| Odsazení středu nástroje | Vzdálenost středu izolační frézy od sjednocené mědi | 0,1 mm |
| Hloubka obrysu | Záporná hloubka samostatného vyřezání | -1,7 mm |
| Průměr nástroje obrysu | Použije se pro kompenzaci uzavřeného profilu | 1 mm |
| Hloubka vrtání | Záporná cílová hloubka vrtáku | -1,8 mm |
| Frézovací posuv | Posuv při izolaci a obrysu | 170 mm/min |
| Posuv do materiálu | Svislý pracovní posuv | 170 mm/min |
| Otáčky vřetena | Příkaz otáček | 12000 RPM |
| Číslo frézovacího nástroje | Číslo nástroje pro izolaci a obrys | 1 |
| Vrtání | Vytvoří operaci vrtání | Zapnuto |
| Vyřezání obrysu | Vytvoří samostatný program obrysu | Vypnuto |
| Obrys v izolaci | Naznačí uzavřený profil izolační hloubkou | Zapnuto |

Samostatné vyřezání je ve výchozím stavu vypnuté, protože aplikace nevytváří přidržovací můstky ani více průchodů.

## Přímé řízení a měření povrchu

| Pole | Význam | Výchozí hodnota |
| --- | --- | --- |
| Kalibrace X/Y/Z | Kroky řadiče na 10 mm | 2500 / 2500 / 2500 |
| Rychlost stroje | Násobek rychlosti generovaných paketů | 100 % |
| Rastr měření | Rozteč měřicích buněk pod obráběcí drahou | 1 mm |
| Bezpečné Z měření | Výška pro přesun sondy | 1 mm |
| Vůle Z | Počet kompenzačních kroků při změně směru | 4 |

Kalibraci neměňte bez měření skutečného pohybu. Po změně panelu nebo pracovních souřadnic je nutné povrch změřit znovu.

## Barvy a přenos nastavení

Barvy vrtání, horní a spodní vrstvy, obrysu, potisku a polohy stroje ovlivňují pouze zobrazení. **Exportovat nastavení** vytvoří JSON profil, **Importovat nastavení** jej načte na jiném počítači. Před použitím importovaného profilu ověřte rozměry, zrcadlení, kalibraci a všechny hloubky.
