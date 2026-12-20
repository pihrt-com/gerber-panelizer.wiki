# Exporty a jejich použití

## Exportovat ZIP

Běžný výrobní ZIP obsahuje jeden korektně sloučený Gerber pro každou zvolenou vrstvu a jeden sloučený Excellon soubor pro vrtání. Použijte jej pro CAM nebo výrobní službu, která přijímá standardní Gerber/Excellon. Export přemapuje apertury, makra i vrtací nástroje a aplikuje pozice, rotace a zrcadlení všech desek.

## Export TrackMaker

TrackMaker ZIP je plochý archiv standardních souborů s běžnými příponami, například `.gtl`, `.gbl`, `.gko` a `.drl`. Slouží pro import celého panelu do TrackMaker PRO bez postupného vybírání vrstev ze vnořených složek. Nejde o proprietární formát TrackMakeru; cílový program stále musí správně importovat Gerber a Excellon.

## Export Wegstr

Wegstr ZIP obsahuje textové G-code programy v pořadí výroby:

1. `01-copper-isolation.txt` – izolace mědi a volitelně naznačení profilu v izolační hloubce.
2. `02-drill.txt` – vrtání seskupené podle průměru; při přechodu mezi průměry je nutná výměna nástroje.
3. `03-board-outline.txt` – volitelné samostatné vyřezání kompenzované o polovinu průměru frézy.

Programy používají milimetry, absolutní souřadnice, levý horní počátek a zápornou osu Y podle vzorků Wegstr. Před spuštěním je otevřete v řadiči, zkontrolujte nástroje, hloubky, pořadí a proveďte suchý běh.

## Přímé řízení Wegstr

Přímé řízení vytváří stejné operace z aktuálního panelu v paměti a odesílá je simulátoru nebo fyzickému řadiči bez mezilehlého ZIPu. Použijte je jen po [provedení celého kontrolního postupu](CS-Prime-rizeni-Wegstr).

## Tisk

Tisk vytváří náhled panelu přes standardní ovladač Windows. Slouží pro kontrolu nebo šablonu, nikoli jako strojový export. Ověřte měřítko podle známého rozměru a vypněte další škálování ovladače tiskárny.

## Který výstup zvolit

| Cíl | Doporučený výstup |
| --- | --- |
| Obecný CAM, výrobní služba nebo archiv výrobních dat | Exportovat ZIP |
| TrackMaker PRO / MIPEC import standardních vrstev | Export TrackMaker |
| Ruční načtení programů do Wegstr | Export Wegstr |
| Wegstr řízený přímo aplikací | Přímé řízení Wegstr |
| Papírová kontrola rozložení | Tisk |
