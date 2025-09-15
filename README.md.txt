Volební výsledky - Scraper

Tento Python skript slouží k extrahování volebních výsledků z webu www.volby.cz (https://www.volby.cz/pls/ps2017nss/) 
pro konkrétní obec v České republice. Výsledky jsou následně uloženy do CSV souboru.

Instalace knihoven

Knihovny, které jsou použity v kódu, jsou uložené v souboru requirements.txt. Pro instalaci doporučuji použít virtuální prostředí. Postup:

Vytvoření virtuálního prostředí:

Windows: python -m venv myenv a myenv\Scripts\activate

macOS/Linux: python3 -m venv myenv a source myenv/bin/activate

Instalace potřebných knihoven: pip install -r requirements.txt

Spuštění projektu

Skript spouštíš se dvěma argumenty: první je odkaz na územní celek, druhý je název výstupního CSV souboru. Příklad:

python main.py "https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=2&xnumnuts=2101" "vysledky_benesov.csv"

Tento příkaz stáhne výsledky pro Benesov a uloží je do souboru vysledky_benesov.csv.

Ukázka použití

Argumenty:

1. Odkaz na volební výsledky pro Benesov: https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=2&xnumnuts=2101

2. Název souboru pro výstup: vysledky_benesov.csv

Spuštění programu:
python main.py "https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=2&xnumnuts=2101" "vysledky_benesov.csv"

Průběh stahování:
Downloading data from selected URL: https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=2&xnumnuts=2101

Saving data to file: vysledky_benesov.csv
All done, closing...

Částečný výstup v CSV:
Code,Location,Registered,Envelopes,Valid,Občanská demokratická strana,Česká pirátská strana,Komunistická strana Čech a Moravy,...
586030,Archlebov,752,415,415,25,0,0,47,1,12,49,9,2,3,1,1,39,1,10,89,0,0,73,0,3,1,0,46,3,0
586048,Blatnice pod Svatým Antonínkem,1733,1066,1055,101,1,1,70,4,50,61,7,9,42,0,2,74,2,40,247,0,2,199,0,7,2,1,133,0,0
586056,Blatnička,356,239,238,16,0,0,14,0,10,17,3,0,1,0,0,23,0,4,58,0,5,42,0,0,0,2,43,0,0
...

Licence

Projekt je distribuován pod MIT licencí (https://opensource.org/licenses/MIT).