# Gerber Panelizer – česká dokumentace

Gerber Panelizer je aplikace pro Windows 10/11 x64, která zpracovává výrobní data DPS lokálně bez odesílání souborů do cloudu. Načítá ZIP, RAR a samostatné soubory Gerber a Excellon, zobrazuje vrstvy, rozmísťuje více desek a vytváří několik druhů výrobních výstupů.

## Rychlý start

1. V ozubeném kole otevřete **Nastavení**, vyberte jazyk a nastavte pracovní plochu stroje.
2. Zkontrolujte bezpečný okraj, mezeru mezi deskami a pravidlo zrcadlení spodní strany.
3. Použijte **Vložit soubory** nebo přetáhněte výrobní ZIP, RAR, Gerber či Excellon na pracovní plochu.
4. Vyberte výrobu horní, spodní nebo obou stran.
5. Přesuňte desky z odkládací plochy ručně nebo stiskněte **Panelizovat**.
6. Zapínejte a vypínejte vrstvy a zkontrolujte obrysy, vrtání, orientaci a umístění každé desky.
7. Podle cílového procesu použijte běžný výrobní ZIP, TrackMaker ZIP, Wegstr ZIP, tisk nebo přímé řízení Wegstr.

## Důležité principy

- Export a tisk používají jen celé desky uvnitř pracovní plochy. Deska protínající její okraj export zablokuje.
- Volba Bottom sama o sobě nezrcadlí data. Zrcadlení se provede jen podle nastavení Off, Mirror X nebo Mirror Y.
- Simulátor Wegstr je výchozí. Připojení fyzického portu vyžaduje potvrzení, ale nenahrazuje nouzové zastavení a dohled obsluhy.
- Desetinná pole přijímají čárku i tečku, například `0,1` i `0.1`.

Pokračujte na [podrobný pracovní postup](CS-Pracovni-postup), [nastavení](CS-Nastaveni) nebo [vysvětlení exportů](CS-Exporty).
