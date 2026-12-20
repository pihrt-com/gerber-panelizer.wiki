# Přímé řízení Wegstr

## Bezpečný postup

1. Dokončete panel a zkontrolujte, že všechny desky leží celé uvnitř pracovní plochy.
2. V Nastavení zkontrolujte bezpečné Z, hloubky, posuvy, otáčky, nástroje, kalibraci a volby operací.
3. Otevřete **Přímé řízení Wegstr**, ponechte vybraný simulátor a stiskněte **Připravit**.
4. Zkontrolujte seznam operací, počet paketů, odhad času a všechna varování.
5. V simulátoru ověřte pořadí izolace, vrtání a případného obrysu, pauzy nástrojů, STOP a návrat souřadnic.
6. Před fyzickým připojením ověřte nouzové zastavení, upnutí, volný pojezd, počátek a správný nástroj.
7. Připojte zvolený COM port až po potvrzení bezpečnostního upozornění.

## Ruční pohyb a souřadnice

Šipky nebo tlačítka ovládají X/Y, `+` a `-` ovládají Z. Rychlost 1 % odešle jeden krokovací paket, 2–100 % pokračuje po dobu držení. Rychloposuv nastaví pouze ruční pohyb na 100 % a nemění výrobní posuvy. Editace nebo nulování souřadnice mění pracovní referenci, nepohybuje strojem. Desetinné souřadnice přijímají čárku i tečku.

## Měření povrchu

Měření navštíví jen buňky rastru protnuté připravenou obráběcí drahou. První dotyk je výšková reference. Po dokončení zkontrolujte počet bodů a rozsah korekcí, potom zapněte kompenzaci pro odpovídající izolační program. Nová příprava, změna panelu nebo pracovního počátku mapu zneplatní.

## Spuštění a výměna nástroje

Vyberte operaci a stiskněte Start. Při dalším `TnM06` se stroj zastaví a zobrazí okno s číslem a popisem nástroje, například průměrem vrtáku. Vyměňte nástroj, zavřete okno a znovu stiskněte **Start / Pokračovat**. STOP zůstává dostupný a ukončí další pohyb po potvrzení aktuálního paketu.

## Co aplikace kontroluje

Aplikace odesílá vždy jeden sedmibajtový paket a čeká na potvrzení připravenosti. Přetížení vřetena, uvolnění/nouzový stav, timeout, aktivní sonda nebo neočekávaná odpověď vyvolají bezpečnostní zastavení. Tato kontrola nenahrazuje fyzické nouzové zastavení ani dohled.
