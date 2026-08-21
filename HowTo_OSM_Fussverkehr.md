# HowTo_OSM_Fussverkehr
## Fusgängerzonen
`highway=pedestrian`

Overpassturbo.eu Fußgängerzonen München
```
[out:json][timeout:180];
// Stadtgebiet laden:
{{geocodeArea:München}}->.a;
// Fußgängerzonen:
(
  way(area.a)
    ["highway"="pedestrian"]["area"!="yes"];
);
// mit Geometrie ausgeben:
out tags geom;
```
Alternativ aktueller Kartenausschnitt
```
[out:json][timeout:25];
// Fußgängerzonen (nur linienhafte Straßen, keine Flächen):
nwr["highway"="pedestrian"]["area"!="yes"]({{bbox}});
// mit Geometrie ausgeben:
out geom;
```


## Schulstraßen und Schulzonen
Schulstraßen siehe https://github.com/MunichWays/OSM/wiki/Schulstrassen

Grundschulen München:
```
[out:json][timeout:180];

// --- Suchgebiet: München
{{geocodeArea:München}}->.a;

// --- Kindergärten
//nwr(area.a)["amenity"="kindergarten"]->.kitas;

// --- Grundschulen (Primarstufe)
// 1) explizit über school:level=primary
nwr(area.a)["amenity"="school"]["school:level"~"(^|;)primary(;|$)", i]->.gs1;
// 2) alternativ über isced:level=1
nwr(area.a)["amenity"="school"]["isced:level"~"(^|;)1(;|$)", i]->.gs2;
// 3) Fallback: Name enthält "Grundschule"
nwr(area.a)["amenity"="school"]["name"~"grundschule", i]->.gs3;

(.gs1; .gs2; .gs3;)->.grundis;

// --- Ausgabe als Punkte
(.kitas; .grundis;);
out tags center;
}}
```
[Beispielkarte Schulstrassen](https://umap.openstreetmap.de/de/map/schulstrassen_141370)

## Trinkwasserbrunnen
Öffentlich zuängliche Trinkwasserspenden

```
[out:json][timeout:90];

// Öffentlich zugängliche Trinkwasserbrunnen und Trinkwasserstellen mit bestätigtem Trinkwasser
// im aktuell sichtbaren Kartenausschnitt
(
  // Allgemeine Trinkwasserstellen
  nwr["amenity"="drinking_water"]["drinking_water"="yes"]
    ["access"!~"^(private|no|customers|permit|delivery|destination)$"]
    ({{bbox}});

  // Öffentlich nutzbare Wasserhähne mit bestätigtem Trinkwasser
  nwr["man_made"="water_tap"]
    ["drinking_water"="yes"]
    ["access"!~"^(private|no|customers|permit|delivery|destination)$"]
    ({{bbox}});

  // Zierbrunnen mit Trinkwasser
  nwr["amenity"="fountain"]
    ["drinking_water"="yes"]
    ["access"!~"^(private|no|customers|permit|delivery|destination)$"]
    ({{bbox}});
);

// Punkte direkt, Flächen und Linien mit Mittelpunkt
out tags center;
```
- Abfrage aktueller Kartenausschnitt OSM: https://overpass-turbo.eu/s/2ve4
- Stadt München Geoportal Karte (Teilmenge): https://geoportal.muenchen.de/portal/kuehle_orte/

## Bänke / Sitzmöglichkeiten

Diese Initiative wurde von der **Radlobby Wien** gestartet – vielen Dank für die tolle Vorarbeit!  
👉 [Alle Infos zum Hintergrund aus Wien](https://www.radlobby.at/wien/potenzialkarte-sitzmoeglichkeiten)

Alle Menschen, die zu Fuß unterwegs sind, brauchen Sitzmöglichkeiten – zum Ausruhen, Warten, als Treffpunkt oder um die Umgebung zu beobachten.  
Viele Ältere und Personen mit Mobilitätseinschränkungen sind sogar auf Sitzmöglichkeiten alle 100 m angewiesen, um selbstbestimmt mobil sein zu können.

👉 [Karte mit Sitzmöglichkeiten in München](https://fahrrad.lima-city.de/Karten/#12.72/11.585420/48.139663/0/sitzmoeglichkeit.2-basemapgrauhgg.1)  

---

## Mitmachen ist einfach!

### Was kannst du tun?
- Bestehende Einträge korrigieren (verschieben, Details ergänzen, ggf. löschen)
- Fehlende Sitzmöglichkeiten erfassen (neu eintragen)
- Orte sammeln, an denen Sitzgelegenheiten fehlen

### Wie geht das?
1. **[App Every Door](https://every-door.app/)** installieren  
2. Unterwegs fehlende Bänke oder Sitzgelegenheiten hinzufügen oder vorhandene ergänzen  
3. Hochladen – beim ersten Mal einfach bei OSM anmelden oder einen Account registrieren  

👉 Bitte nehmt euch kurz die Zeit und legt einen **[kostenlosen OSM-Account](https://www.openstreetmap.org/user/new)** an. Danach ist das Eintragen mit der App Every Door ganz einfach!

- [Schritt-für-Schritt-Anleitung mit Bildern](https://boeschcloud.plepe.at/index.php/s/zJGBzpQ3e8BkBw5)

---

## Ausführlichere Anleitungen & weitere Tools
- [PDF: Sitzmöglichkeiten korrigieren, erfassen, wünschen](https://www.radlobby.at/sites/default/files/documents/2025-08/anleitung-sitzmoeglichkeiten-korrigieren-erfassen-wuenschen.pdf)  
- [Web-Anleitung Radlobby Wien](https://geht-doch.wien/konsumfreie-sitzmoeglichkeiten/anleitung-sitzmoglichkeiten-korrigieren-erfassen-wunschen/)

Dazu brauchst du **kein Vorwissen** – nur Spaß am Mitmachen im „digitalen Spielplatz“ OpenStreetMap.

Einfache Heatmap zum Lücken erkennen: [Sitzbänke Heatmap](https://umap.openstreetmap.de/de/map/sitzbanke-heatmap_109661)

![Sitzbaenke-Schlachhofviertel-vorher-nachher](https://www.munichways.de/wp-content/uploads/2025/08/Sitzbaenke-Schlachhofviertel-vorher-nachher.png)

Tipp: auch an Bushaltestellen die Bänke separat eintragen.

---

## uMap Karte Heatmap Sitzbänke

Aktueller Kartenausschnitt:
in https://overpass-turbo.eu/ eingeben: 
```
[out:json][timeout:180];
(
  nwr["amenity"="bench"]({{bbox}});
  nwr["highway"="bus_stop"]["bench"!="no"]({{bbox}});
  nwr["leisure"="picnic_table"]({{bbox}});
);
out tags center;
```
**in uMap als url:**
```
https://overpass-api.de/api/interpreter?data=[out:json];(nwr[amenity=bench]({south},{west},{north},{east});nwr[highway=bus_stop][bench!=no]({south},{west},{north},{east}););out center;
```

`out center` bedeutet alle Ergebnisse werden immer als Punkt angezeigt, auch Flächen

- in uMap neue Ebene Symbol "Daten importieren" auswählen, als url eingeben, "Link zur Ebene als Remote-Data".
  - Format "osm"
  - **Dynamisch: ON**
  - **Proxy Anforderung: OFF**
- Einzelnen Bänke anzeigen: Ebene als Kreis
- Erweiterte Eigenschaften: Standard Zoomstufe: 14 bis 99 (größere Kartenausschnitte können zu lange Ladezeiten verursachen)

Ganz München:
```
https://overpass-api.de/api/interpreter?data=[out:json];nwr[amenity=bench](area:3600062428);out center;
```
Wichtg: 'Dynamisch: ON, Proxy request: OFF, Format: osm'

```
Neuhausen-Nymphenburg
vorher (2025-10):
https://overpass-api.de/api/interpreter?data=%5Bout%3Axml%5D%5Btimeout%3A60%5D%3Barea(3600056390)-%3E.a%3B(nwr(area.a)%5B%22amenity%22%3D%22bench%22%5D%3Bnwr(area.a)%5B%22highway%22%3D%22bus_stop%22%5D%5B%22bench%22!%3D%22no%22%5D%3B)%3Bout%20tags%20center%20qt%3B

neu (2025-11-03) klappt auch nicht
https://overpass-api.de/api/interpreter?data=[out:json];nwr[amenity=bench](area:3600054387);out center;
https://overpass-api.de/api/interpreter?data=[out:json];nwr[amenity=bench](Barea:3600054387);out center;
```

## Karte je Bezirk
Für bessere Performance eine eigene Karte je Bezirk

### Overpassturbo Sitzbänke je Bezirk
Fix für Historie:
```
[out:json][timeout:180];
// Stadtbezirk als Area
{{geocodeArea:Neuhausen-Nymphenburg}}->.a;
// Sitzgelegenheiten + Bushaltestellen (ohne bench=no)
(
  nwr(area.a)["amenity"="bench"];
  nwr(area.a)["highway"="bus_stop"]["bench"!="no"];
  nwr(area.a)["leisure"="picnic_table"];
);
// immer als Punkt ausgeben
out tags center;
```
uMap Einstellungen (global > Symbol Zahnrad):
- Bildzeichenform: Kreis
- Popupform: Seitenleiste
- Popup Vorlage:
```
# {name}
{amenity} {highway}
{material} - {colour}
Sitzplätze: {seats}
Rückenlehne: {bachrest} - Armlehne: {armrest}
Beleuchtet: {lit} - Überdacht: {shelter}
{description}
[[https://github.com/MunichWays/OSM/wiki/HowTo_OSM_Fussverkehr|HowTo OSM Fussverkehr]]
```
- BA01 Altstadt-Lehel: 55454 = Barea(3600055454)
- BA02 Ludwigsvorstadt-Isarvorstadt: 55563 = Barea(3600055563)
- BA03 Maxvorstadt: 55598 = Barea(3600055598)
- BA04 Schwabing-West: 55644 = Barea(3600055644)
- BA05 Au-Haidhausen: 55688 = Barea(3600055688)
- BA06 Sendling: 55718 = Barea(3600055718)
- BA07 Sendling-Westpark: 55735 = Barea(3600055735)
- BA08 Schwanthalerhöhe: 55749 = Barea(3600055749)
- BA09 Neuhausen-Nymphenburg: 54387 = Barea(3600054387), [MunichWays Bezirksausschüsse – BA09](https://www.munichways.de/bezirksausschuesse/#toggle-id-12)
- BA10 Moosach: 55800 = Barea(3600055800)
- BA11 Milbertshofen-Am Hart: 55845 = Barea(3600055845)
- BA12 Schwabing-Freimann: 56390 = Barea(3600056390), [MunichWays Bezirksausschüsse – BA12](https://www.munichways.de/bezirksausschuesse/#toggle-id-12)
- BA13 Bogenhausen: 55914 = Barea(3600055914)
- BA14 Berg am Laim: 55960 = Barea(3600055960)
- BA15 Trudering-Riem: 56012 = Barea(3600056012)
- BA16 Ramersdorf-Perlach: 56081 = Barea(3600056081)
- BA17 Obergiesing-Fasangarten: 56143 = Barea(3600056143)
- BA18 Untergiesing-Harlaching: 56395 = Barea(3600056395), [MunichWays Bezirksausschüsse – BA18](https://www.munichways.de/bezirksausschuesse/#toggle-id-18)
- BA19 Thalkirchen-Obersendling-Forstenried-Fürstenried-Solln: 56184 = Barea(3600056184)
- BA20 Hadern: 56224 = Barea(3600056224)
- BA21 Pasing-Obermenzing: 56267 = Barea(3600056267)
- BA22 Aubing-Lochhausen-Langwied: 56303 = Barea(3600056303)
- BA23 Allach-Untermenzing: 56338 = Barea(3600056338)
- BA24 Feldmoching-Hasenbergl: 56364 = Barea(3600056364)
- BA25 Laim: 54374 = Barea(3600054374)
---
### Overpassturbo Stadtbezirk
```
[out:json][timeout:60];

// Stadtbezirk 09 Neuhausen-Nymphenburg
rel["boundary"="administrative"]["admin_level"="9"]["name"="Neuhausen-Nymphenburg"];

// gesamte Geometrie ausgeben
out geom;
```
uMap Einstellungen:
- Pop-Up Vorlage:
```
# {official_name}
OSM admin_level: {admin_level}
[[https://github.com/MunichWays/OSM/wiki/Nachbarschaftsviertel-(Definition)|Grenzen - Definitionen]]

```
## Für OSM-Expert:innen und Interessierte – verwendete Keys
Zu den erfassten Sitzmöglichkeiten zählen:
- `bench` – Sitzbank  
- `chair` – Stuhl / Sessel  
- `lounger` – Liege  
- `seat` – Sitzplatz allgemein  
- `picnic_table` – Tisch mit Bänken  
- `picnic_site` – Rastplatz  
- `parklet` – kleine Aufenthaltsfläche im Straßenraum  
- konsumfreie **Schanigärten / Grätzloasen**

✨ **Jede eingetragene Bank hilft Menschen, die zu Fuß unterwegs sind, und macht unsere Städte lebenswerter.**

