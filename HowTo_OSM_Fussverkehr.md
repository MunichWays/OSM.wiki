# HowTo_OSM_Fussverkehr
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

## uMap Karte Heatmap Sitzbänke
### Dynamisch ladende OSM Daten
funktionierende Abfrage Sitzbänke:
OSM-XML (empfohlen für uMap „Format: OSM“)
- uMap → Layer → Remote data
- Format: OSM
- URL:
`https://overpass-api.de/api/interpreter?data=[out:xml][timeout:60];(node["amenity"="bench"]({south},{west},{north},{east});way["amenity"="bench"]({south},{west},{north},{east});relation["amenity"="bench"]({south},{west},{north},{east});node["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east});way["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east});relation["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east}););out tags center qt;`

### Einstellungen
- Ausgelagerte Daten: Dynamisch > ON
-Ebenentyp → Heatmap aktivieren
- Radius der Heatmap: 65 - optisch ungefähr. Das geht nicht genau auf 80 oder 100 Meter, weil unterschiedlich je Zoomstufe.
- Erweiterte Optionen: Zoomstufe von 14 bis maximal (25?) - wichtig für die ohnehin schon schwache Ladegeschwindigkeit.

## Karte je Bezirk
Für bessere Performance eine eigene Karte je Bezirk

### Overpassturbo Stadtbezirk
```
[out:json][timeout:60];

// Stadtbezirk 09 Neuhausen-Nymphenburg
rel["boundary"="administrative"]["admin_level"="9"]["name"="Neuhausen-Nymphenburg"];

// gesamte Geometrie ausgeben
out geom;
```
uMap Einstellungen:
- Farbe der Füllung: weiß
- Deckkraft: 0
- Pop-Up Form:
```
# {official_name}
OSM admin_level: {admin_level}
[[https://github.com/MunichWays/OSM/wiki/Nachbarschaftsviertel-(Definition)|Grenzen - Definitionen]]

```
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
);

// als Punkte ausgeben (auch für ways/relations)
out tags center;
```
uMap Einstellungen:
- Farbe der Füllung: weiß
- Deckkraft: 0
- Pop-Up Form:
```
{amenity} {highway}
{material} - {colour}
Sitzplätze: {seats}
Rückenlehne: {bachrest} - Armlehne: {armrest}
Beleuchtet: {lit} - Überdacht: {shelter}
{name}
{description}
[[https://github.com/MunichWays/OSM/wiki/HowTo_OSM_Fussverkehr|HowTo OSM Fussverkehr]]
```
### Dynamische URL je Bezirk
Hier muss die richtige Area-ID für den Bezirk verwendet werden
```
https://overpass-api.de/api/interpreter?data=%5Bout%3Axml%5D%5Btimeout%3A60%5D%3Barea(3600056390)-%3E.a%3B(nwr(area.a)%5B%22amenity%22%3D%22bench%22%5D%3Bnwr(area.a)%5B%22highway%22%3D%22bus_stop%22%5D%5B%22bench%22!%3D%22no%22%5D%3B)%3Bout%20tags%20center%20qt%3B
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

✨ **Jede eingetragene Bank hilft Menschen, die zu Fuß unterwegs sind, und macht unsere Städte lebenswerter.**

