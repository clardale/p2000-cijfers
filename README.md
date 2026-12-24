# P2000-cijfers: meldingen per maand, provincie en plaats

Hoe vaak brandweer, ambulance en politie in Nederland worden gealarmeerd via P2000, geteld uit de
openbare meldingen op [p2000overzicht.nl](https://p2000overzicht.nl/cijfers). Vrij te gebruiken onder
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): noem *P2000 Overzicht* als bron.

| bestand | inhoud |
|---|---|
| `data/cijfers-plaats.csv` | per maand en plaats: brandweer, ambulance, politie, onbekend, totaal |
| `data/cijfers-provincie.csv` | hetzelfde per provincie |
| `data/cijfers.json` | alles, met uitleg en licentie |

Kolommen: `maand` (JJJJ-MM), `provincie`, `plaats`, `brandweer`, `ambulance`, `politie`, `onbekend`,
`totaal` en `dagen_geteld`. De telling begint op 13 november 2026, dus de eerste maand is niet volledig:
deel door `dagen_geteld` om maanden te vergelijken. Het is een telling van wat P2000 publiek maakt, geen
officiële cijfers van de veiligheidsregio's.

Sinds 24 december 2026 tellen ambulances die zonder noodgeval ergens gaan klaarstaan niet meer mee, ook niet
in eerdere maanden. De aantallen zijn daardoor lager dan in oudere versies van deze bestanden, vooral in
Voorburg, Nootdorp en Naaldwijk.

Deze map wordt elke week bijgewerkt (zie `.github/workflows/bijwerken.yml`). De actuele bestanden staan
ook op `https://p2000overzicht.nl/data/` (zelfde namen).

```python
import csv, urllib.request
url = "https://raw.githubusercontent.com/clardale/p2000-cijfers/main/data/cijfers-plaats.csv"
rijen = list(csv.DictReader(urllib.request.urlopen(url).read().decode().splitlines()))
print(max(rijen, key=lambda r: int(r["totaal"]))["plaats"])
```

Live meldingen per plaats (JSON), een kalender voor Home Assistant en de uitleg van capcodes en
spoedcodes: [p2000overzicht.nl](https://p2000overzicht.nl).
