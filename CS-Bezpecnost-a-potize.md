# Bezpečnost a řešení potíží

## Před každou výrobou

- Zkontrolujte rozměry panelu, orientaci Bottom, pracovní počátek a směry os.
- Ověřte upnutí, volný pohyb vřetena, bezpečné Z, průměr a délku nástroje.
- Porovnejte hloubky s tloušťkou materiálu a podkladovou deskou.
- Nejprve použijte simulátor, potom suchý běh nad materiálem a až následně mělký zkušební řez.
- Mějte dostupné fyzické nouzové zastavení a stroj nenechávejte bez dozoru.

## Časté potíže

| Příznak | Postup |
| --- | --- |
| Desetinná hodnota se neuloží | Verze 0.3.9 přijímá `1,2` i `1.2`; zkontrolujte také povolený rozsah a znaménko hloubky. |
| Chybí vrstva | Otevřete Podrobnosti importu a přiřaďte nerozpoznaný Gerber správné výrobní vrstvě. |
| Export je zablokovaný | Přesuňte celou desku dovnitř pracovní plochy; protínání okraje není dovoleno. |
| Spodní strana je obrácená | Zkontrolujte volbu Bottom a pravidlo Off/Mirror X/Mirror Y. |
| Wegstr se zastavil během vrtání | Přečtěte okno výměny nástroje, vložte požadovaný vrták a znovu stiskněte Start / Pokračovat. |
| Start není dostupný po změně panelu | Změna panelu záměrně odstraní staré připravené operace; stiskněte Připravit znovu. |
| Řadič neodpovídá | Použijte STOP, zkontrolujte port a napájení, případně odpojte a znovu připojte až po ustálení řadiče. |

## Diagnostický log

Přenosná verze zapisuje `gerber-panelizer.log` vedle EXE, pokud je složka zapisovatelná. Instalovaná verze obvykle používá `%LOCALAPPDATA%\GerberPanelizer\logs`. Log se rotuje při velikosti 2 MB a může obsahovat místní cesty, proto jej před sdílením zkontrolujte.
