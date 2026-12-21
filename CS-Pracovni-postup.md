# Postup od importu po hotový panel

## 1. Příprava výrobních dat

Z CAD/CAM systému exportujte Gerber vrstvy a vrtání Excellon. Aplikace z Fusionu/EAGLE používá složky s Gerbery a vrtáním; BOM, pick-and-place a ostatní montážní soubory ignoruje. Profil desky musí obsahovat skutečné kontury a výřezy.

## 2. Import

Tlačítko **Vložit soubory** přijímá ZIP, RAR, samostatné Gerbery a Excellon. Stejné soubory lze přetáhnout na panel. Pokud rozpoznaný Gerber nemá určitelnou výrobní vrstvu, aplikace požádá o její přiřazení. Po importu otevřete **Podrobnosti** a zkontrolujte všechna varování.

## 3. Výrobní strana

Volba **horní**, **spodní** nebo **obě** určuje zahrnuté měděné a související vrstvy. Spodní strana se zrcadlí pouze tehdy, když je v Nastavení zvoleno Mirror X nebo Mirror Y. Orientaci vždy ověřte podle textu, konektorů a nesymetrických otvorů.

## 4. Ruční rozmístění

Načtené desky se zobrazí na odkládací ploše napravo od stroje. Přetáhněte je dovnitř panelu. Levým tažením z prázdné plochy vytvoříte výběrový obdélník; zasažené desky se zvýrazní a tažením jedné z nich přesunete celou skupinu. Ctrl přidává nebo odebírá jednotlivé desky. Tlačítka Zpět a Dopředu nebo Ctrl+Z a Ctrl+Y procházejí až 100 ručních přesunů; skupinový přesun je jeden krok a nový přesun po návratu odstraní původní větev Dopředu. Import, panelizace, změna pracovní plochy, smazání nebo duplikování desky historii vyčistí. Pravé tlačítko ukáže název desky a její vrstvy, Delete odstraní výběr. Během obrábění Wegstr, čekání na výměnu nástroje nebo ručního pohybu stroje nelze desky táhnout ani použít historii.

## 5. Automatická panelizace

Tlačítko **Panelizovat** nahradí ruční pozice automatickým rozmístěním se zadaným bezpečným okrajem a mezerami. Povolená rotace dovoluje otočení o 90°. Desky, které se nevejdou, zůstanou na odkládací ploše.

## 6. Kontrola

Filtry vrstev mění pouze náhled. Zkontrolujte profil, vrtání, měď, orientaci Bottom, mezery a úplné umístění uvnitř pracovní plochy. Kolečko přibližuje, prostřední tlačítko nebo mezerník s tažením posouvá náhled a Home zobrazí celý pracovní prostor.

## 7. Uložení projektu

**Uložit projekt** uchová zdrojové cesty, vybrané desky, pozice a transformace. Projekt přenášejte společně se zdrojovými výrobními daty, protože používá relativní cesty.

## 8. Výstup

Vyberte [export podle cílového zařízení](CS-Exporty). Před výrobou otevřete výsledné soubory v cílovém programu nebo řadiči, proveďte kontrolu drah a suchý běh nad materiálem.
